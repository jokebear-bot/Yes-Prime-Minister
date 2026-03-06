# 三省六部制项目架构分析

> 基于 https://github.com/cft0808/edict 的深度分析
> 为 AI 唐宁街10号项目提供架构参考

---

## 一、整体架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                     用户交互层                               │
│  (飞书 / Telegram / Signal / QQ)                            │
└──────────────────────┬──────────────────────────────────────┘
                       │ 下旨
┌──────────────────────▼──────────────────────────────────────┐
│                    Agent 编排层                              │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ 太子    │ │ 中书省   │ │ 门下省   │ │ 尚书省   │        │
│  │ (分拣)  │ │ (规划)   │ │ (审议)   │ │ (派发)   │        │
│  └────┬────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘        │
│       │           │            │            │               │
│       └───────────┴────────────┴────────────┘               │
│                          │                                  │
│       ┌──────────┬───────┴───────┬──────────┐              │
│       ▼          ▼               ▼          ▼               │
│    ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐       │
│    │ 户部 │  │ 礼部 │  │ 兵部 │  │ 刑部 │  │ 工部 │       │
│    └──────┘  └──────┘  └──────┘  └──────┘  └──────┘       │
└─────────────────────────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    数据与看板层                              │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ 军机处看板   │ │ 奏折阁       │ │ 模型配置     │        │
│  │ (Kanban)     │ │ (归档)       │ │ (热切换)     │        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、核心设计思想

### 1. 制度性审核 (Institutional Review)

**传统 Multi-Agent 框架的问题：**
- CrewAI: "你们自己聊，聊完给我结果"
- AutoGen: 缺乏强制质量关卡
- 结果：无法复现、无法审计、无法干预

**三省六部的解决方案：**
```
中书省规划 → 门下省审议 → [准奏/封驳] → 尚书省派发
                ↑
         强制质量关卡（不可跳过）
```

**对唐宁街10号的启发：**
- 汉弗莱 = 门下省（审议/阻挠）
- 伯纳德 = 尚书省（协调/翻译）
- 首相 = 皇上（最终决策）

### 2. 权限矩阵 (Permission Matrix)

```
From ↓ \ To →  太子  中书  门下  尚书  户部  礼部  兵部  刑部  工部
太子            —     ✅
中书省          ✅    —     ✅    ✅
门下省                ✅    —     ✅
尚书省                ✅    ✅    —     ✅     ✅     ✅     ✅     ✅
六部+吏部                   ✅
```

**关键洞察：**
- 不是每个 Agent 都能直接联系其他 Agent
- 必须通过规定的流程路径
- 防止"Agent 混乱聊天"

**对唐宁街10号的启发：**
- 首相不能直接命令执行（必须通过汉弗莱）
- 汉弗莱不能直接拒绝（必须用流程阻挠）
- 伯纳德只能在中间传话

### 3. 状态机设计 (State Machine)

```
皇上下旨 → 太子分拣 → 中书规划 → 门下审议 → 已派发 → 执行中 → 待审查 → ✅ 已完成
              │           │           │
              └───────────┴───────────┘
                      封驳 (Blocked)
```

**9 大任务状态：**
1. `pending` - 待分拣
2. `planning` - 规划中
3. `reviewing` - 审议中
4. `dispatched` - 已派发
5. `executing` - 执行中
6. `review_pending` - 待审查
7. `completed` - 已完成
8. `blocked` - 封驳/阻塞
9. `cancelled` - 已取消

**对唐宁街10号的启发：**
```
首相提议 → 汉弗莱评估 → [阻挠/通过] → 伯纳德协调 → 执行中 → 变形完成/失败
              │
              └── 宪政危机 (Constitutional Crisis)
```

---

## 三、技术实现要点

### 1. Agent 定义方式

每个 Agent 是一个独立的工作空间：

```
edict/
├── agents/
│   ├── taizi/
│   │   └── SOUL.md          # 人格定义 + 工作流规则
│   ├── zhongshu/
│   │   └── SOUL.md
│   ├── menxia/
│   │   └── SOUL.md
│   └── ...
```

**SOUL.md 核心内容：**
- 角色人格（语气、风格、口头禅）
- 职责范围（能做什么、不能做什么）
- 工作流规则（输入什么、输出什么）
- 数据清洗规范（处理用户输入）

### 2. 任务流转机制

**数据存储：**
```json
{
  "task_id": "uuid",
  "title": "旨意标题",
  "content": "原始内容",
  "status": "planning",
  "from": "taizi",
  "to": "zhongshu",
  "created_at": "timestamp",
  "history": [
    {"agent": "taizi", "action": "分拣", "output": "..."},
    {"agent": "zhongshu", "action": "规划", "output": "..."}
  ]
}
```

**流转触发：**
- 文件系统监听（inotify）
- 定时轮询（15秒）
- API 主动推送

### 3. 看板实现

**技术栈：**
- 前端：React 18 + TypeScript + Vite + Zustand
- 后端：Python http.server（纯标准库，零依赖）
- 通信：RESTful API + 文件系统

**核心功能：**
- Kanban 看板（按状态列展示）
- 省部过滤 + 全文搜索
- 心跳徽章（🟢活跃 🟡停滞 🔴告警）
- 任务详情 + 完整流转链
- 操作按钮（叫停/取消/恢复）

### 4. 配置管理

**openclaw.json 注册 Agent：**
```json
{
  "agents": [
    {
      "id": "taizi",
      "name": "太子",
      "workspace": "agents/taizi",
      "permissions": ["zhongshu"]
    },
    {
      "id": "zhongshu",
      "name": "中书省",
      "workspace": "agents/zhongshu",
      "permissions": ["menxia", "shangshu"]
    }
  ]
}
```

---

## 四、对唐宁街10号的架构建议

### 1. 简化版核心三角

```
首相 (PM)
  │ 下旨
  ▼
汉弗莱 (Humphrey) ─────┐
  │ 阻挠/引导          │ 翻译
  ▼                    │
伯纳德 (Bernard) ◄─────┘
  │ 协调
  ▼
[执行结果]
```

### 2. 状态机设计

```
首相提议 → 汉弗莱评估 → 阻挠等级判定 → [通过/软阻挠/强硬阻挠/宪政危机]
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    ▼                         ▼                         ▼
                 直接执行                  伯纳德翻译                  首相坚持
                    │                    解释真实含义                    │
                    ▼                         │                         ▼
                 完成                    首相重新考虑               强行推动
                                              │                         │
                                              ▼                         ▼
                                           修改/放弃               变形执行
```

### 3. 阻挠指数算法

```python
def calculate_obstruction_level(policy):
    """
    计算汉弗莱的阻挠等级 (0-10)
    """
    score = 0
    
    # 影响现有官僚体系的程度
    if affects_civil_service(policy):
        score += 3
    
    # 需要跨部门协调的数量
    score += len(get_involved_departments(policy)) * 0.5
    
    # 与既有政策的冲突程度
    score += check_policy_conflicts(policy) * 2
    
    # 公众关注度（越受关注越阻挠，怕出错）
    if high_public_attention(policy):
        score += 2
    
    # 时间压力（越急越阻挠，显得慎重）
    if urgent_deadline(policy):
        score += 1
    
    return min(10, int(score))
```

### 4. 伯纳德翻译机制

```python
def bernard_translate(humphrey_speech):
    """
    把汉弗莱的长难句翻译成人话
    """
    # 1. 提取核心动词
    core_action = extract_action(humphrey_speech)
    
    # 2. 识别潜台词
    subtext = identify_subtext(humphrey_speech)
    
    # 3. 生成翻译
    translation = f"他的意思是：{subtext}"
    
    # 4. 添加伯纳德式吐槽（可选）
    if obstruction_level > 7:
        translation += "（这基本上是不可能的）"
    
    return translation
```

### 5. 项目文件结构建议

```
downing-street-ai/
├── README.md
├── requirements.txt
├── config/
│   └── cabinet.json          # 内阁配置（Agent注册）
├── agents/
│   ├── humphrey/
│   │   ├── SOUL.md           # 汉弗莱人格定义
│   │   ├── obstruction.py    # 阻挠算法
│   │   └── latin_quotes.txt  # 拉丁语词库
│   └── bernard/
│       ├── SOUL.md           # 伯纳德人格定义
│       └── translator.py     # 翻译模块
├── core/
│   ├── cabinet_meeting.py    # 内阁会议主流程
│   ├── policy_flow.py        # 政策流转引擎
│   └── state_machine.py      # 状态机实现
├── dashboard/
│   ├── whitehall.html        # 白厅看板
│   └── server.py             # 看板服务器
├── data/
│   └── policies/             # 政策存储（JSON）
└── tests/
    └── test_cabinet.py       # 单元测试
```

### 6. 关键技术决策

| 决策项 | 三省六部方案 | 唐宁街10号建议 |
|--------|--------------|----------------|
| Agent数量 | 12个（太子+三省+六部+吏部+早朝） | 3个核心（汉弗莱+伯纳德+PM） |
| 通信方式 | 文件系统 + API | 简化版：直接函数调用 |
| 看板 | React + Python后端 | 可选：先CLI，后加看板 |
| 部署 | Docker + OpenClaw | 纯Python，降低依赖 |
| 数据存储 | JSON文件 | SQLite或JSON |

---

## 五、开发路线图

### Phase 1: 核心三角 MVP
- [ ] 创建汉弗莱 SOUL.md（阻挠人格）
- [ ] 创建伯纳德 SOUL.md（翻译人格）
- [ ] 实现基础对话流程（PM → Humphrey → Bernard）
- [ ] 阻挠指数算法（0-10级）

### Phase 2: 政策执行
- [ ] 政策状态机（提议→评估→执行→完成）
- [ ] 伯纳德翻译器（长难句→人话）
- [ ] 宪政危机机制（PM强行推动）

### Phase 3: 看板与扩展
- [ ] 白厅看板（政策进度可视化）
- [ ] 大臣部门扩展（财政部、外交部等）
- [ ] 历史记录与回放

---

## 六、参考资源

- **edict 项目**: https://github.com/cft0808/edict
- **架构文档**: edict/docs/task-dispatch-architecture.md
- **OpenClaw**: https://openclaw.ai
- **Yes, Prime Minister**: BBC经典政治喜剧

---

*"The only way to understand the Press is to remember that they pander to their readers' prejudices."* 
— Sir Humphrey Appleby
