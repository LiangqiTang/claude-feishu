# Claude-Feishu 设计文档

**日期**: 2026-03-31
**版本**: v1.0 (MVP)
**作者**: 唐骏宸

## 概述

通过飞书机器人与终端 Claude Code 进行双向交互。用户在飞书中给机器人发消息，指挥终端执行任务。

### 设计原则

1. **迭代开发**: MVP → 增强版 → 完整版
2. **可复用性**: 不硬编码用户 ID，支持多用户
3. **扩展性**: 模块分离，为未来功能预留接口
4. **安全性**: 多种安全模式可选

## 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        飞书 (Feishu)                             │
│  ┌──────────────┐                    ┌──────────────┐          │
│  │  用户        │───私聊消息───→│   机器人      │          │
│  └──────────────┘                    └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    lark-cli (已配置好)                           │
│  +chat-messages-list  ←→  +messages-send                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   claude-feishu (Python)                         │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  1. Poller (轮询器)         ← config.json                 │ │
│  │     - 间隔: 2-3秒 (可配置)                                 │ │
│  │     - 调用 +chat-messages-list                              │ │
│  └───────────────────────────────────────────────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  2. Message Router (消息路由器)                             │ │
│  │     - 过滤: 只处理授权用户的消息                            │ │
│  │     - 去重: 根据 last_processed_id                         │ │
│  │     - 解析: /命令 vs 自然语言                               │ │
│  └───────────────────────────────────────────────────────────┘ │
│                              │                                   │
│              ┌─────────────┼─────────────┐                     │
│              ▼             ▼             ▼                     │
│  ┌───────────────┐ ┌──────────┐ ┌───────────────┐            │
│  │ 3. Command    │ │ 4. LLM   │ │ 5. System     │            │
│  │    Handler    │ │ Parser   │ │    Commands   │            │
│  │  (MVP 阶段)   │ │(方案二)  │ │ (/mode, /help)│            │
│  └───────────────┘ └──────────┘ └───────────────┘            │
│              │             │             │                     │
│              └─────────────┼─────────────┘                     │
│                            ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  6. Executor (执行器)                                      │ │
│  │     - 安全模式检查 (白名单/确认/完全信任)                  │ │
│  │     - 执行 shell 命令                                      │ │
│  │     - 捕获输出和错误                                       │ │
│  └───────────────────────────────────────────────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  7. Responder (回复器)                                     │ │
│  │     - 格式化输出 (简洁/详细模式)                            │ │
│  │     - 调用 +messages-send 发回飞书                         │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    状态持久化 (state.json)                       │
│  {                                                               │
│    "last_processed_id": "om_xxx",                              │
│    "last_processed_time": "2026-03-31T11:15:39+08:00",      │
│    "security_mode": "whitelist",  // trust/whitelist/confirm   │
│    "output_mode": "detailed",     // concise/detailed          │
│    "allowed_users": ["ou_xxx"],   // 授权用户列表              │
│    "admin_user": "ou_xxx",        // 管理员（可以修改配置）    │
│    "config": {                                                    │
│      "poll_interval": 2,                                         │
│    },                                                            │
│    "pending_confirmation": null,  // 预留: 等待确认的命令      │
│    "pending_tasks": [],           // 预留: 方案三的任务队列     │
│    "task_history": []             // 预留: 历史记录             │
│  }                                                               │
└─────────────────────────────────────────────────────────────────┘
```

## 目录结构

```
claude-feishu/
├── README.md
├── CLAUDE.md                    # 全局要求定义
├── .gitignore
├── requirements.txt              # Python 依赖
│
├── feishu_listener.py           # 主入口（MVP）
│
├── src/                          # 源代码（为方案二、三预留）
│   ├── __init__.py
│   ├── config.py                 # 配置管理
│   ├── poller.py                 # 轮询器
│   ├── router.py                 # 消息路由器
│   ├── handlers/                 # 消息处理器
│   │   ├── __init__.py
│   │   ├── command_handler.py    # /命令 处理
│   │   ├── llm_parser.py         # LLM 解析（方案二）
│   │   └── system_commands.py    # 系统命令（/mode, /help）
│   ├── executor.py               # 命令执行器（含安全检查）
│   ├── responder.py              # 回复格式化器
│   └── state.py                  # 状态管理
│
├── data/
│   └── state.json                # 状态文件（gitignore）
│
├── config/
│   └── config.json               # 配置文件（可选）
│
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-03-31-claude-feishu-design.md
```

**MVP 阶段的简化**:
- 先把所有代码都放在 `feishu_listener.py` 一个文件里
- 后面方案二、三再拆分到 `src/` 目录

## 命令设计

### 系统命令（控制机器人本身）

```
/mode <trust|whitelist|confirm>  - 切换安全模式
/output <concise|detailed>       - 切换输出格式
/poll <seconds>                   - 修改轮询间隔
/help                             - 显示帮助
/status                           - 显示当前状态
/history [n]                      - 查看历史任务（预留，方案三）
```

### 任务命令（执行具体操作）

```
/run <command>                    - 执行 shell 命令
/read <file>                      - 读取文件
/write <file> <content>           - 写入文件（预留）
/git <command>                    - Git 操作
/claude <request>                 - 调用 Claude Code（预留，方案二）
```

### 自然语言（关键词识别，MVP 阶段简化版）

- "执行 xxx" → `/run xxx`
- "读取 xxx" → `/read xxx`
- "git status" → `/git status`
- "切换到信任模式" → `/mode trust`

### 回复格式

**简洁模式**:
```
✓ 命令执行成功
输出:
...
```

**详细模式**:
```
══════════════════════════════════════
命令: git status
耗时: 0.12s
退出码: 0
══════════════════════════════════════
输出:
On branch main
Your branch is up to date.
══════════════════════════════════════
```

## 安全模式设计

### 三种安全模式

| 模式 | 说明 | 使用场景 |
|------|------|---------|
| `trust` | 完全信任，执行任何命令 | 你完全信任的环境 |
| `whitelist` | 只允许白名单命令（默认） | 日常使用，平衡安全和方便 |
| `confirm` | 每次执行前都需要确认 | 最安全，适合危险操作 |

### 默认白名单命令

```python
WHITELIST = [
    # Git
    "git status", "git log", "git diff", "git add", "git commit",
    "git push", "git pull", "git checkout", "git branch",

    # 文件操作（只读）
    "cat", "ls", "pwd", "find", "grep", "head", "tail", "tree",

    # 项目相关
    "npm", "yarn", "pnpm", "python", "pip",

    # 系统信息
    "whoami", "hostname", "date", "echo",

    # Claude Code 相关（预留）
    "claude",
]
```

### 确认模式流程

```
用户: /run rm -rf .
机器人: ⚠️ 危险命令！确认执行？回复 "yes" 确认
用户: yes
机器人: 执行中...
```

## 数据流程（单条消息的完整生命周期）

```
1. Poller 轮询
   ↓
   lark-cli im +chat-messages-list --user-id ou_xxx --sort asc --start <last_time>
   ↓
   获取新消息列表

2. Router 过滤和去重
   ↓
   - 只保留授权用户发送的
   - 只保留 message_id > last_processed_id 的
   - 跳过机器人自己发的
   ↓
   得到待处理消息

3. Parser 解析
   ↓
   如果以 / 开头 → 命令模式
   否则 → 自然语言模式（MVP 阶段关键词匹配）
   ↓
   解析出意图和参数

4. System Command Check
   ↓
   如果是系统命令（/mode, /help 等）→ 直接处理
   否则 → 继续

5. Security Check
   ↓
   根据当前 security_mode 检查
   - trust: 直接通过
   - whitelist: 检查是否在白名单
   - confirm: 要求用户确认
   ↓
   安全检查通过

6. Executor 执行
   ↓
   subprocess.run() 执行命令
   捕获 stdout、stderr、exit_code
   ↓
   得到执行结果

7. Responder 格式化
   ↓
   根据 output_mode 格式化
   - concise: 简洁输出
   - detailed: 详细输出
   ↓
   得到回复文本

8. Send Reply
   ↓
   lark-cli im +messages-send --user-id ou_xxx --text <reply>
   ↓
   回复发送成功

9. Update State
   ↓
   更新 last_processed_id
   更新 last_processed_time
   （可选）记录到 task_history
   ↓
   保存 state.json
```

## 初始化流程（第一次运行）

```
1. 检测 lark-cli 是否已配置
   ↓
2. 获取当前用户的 open_id（从 lark-cli config show）
   ↓
3. 询问："是否只监听与你的私聊？[Y/n]"
   ↓
4. 如果是，设置 allowed_users = [当前用户]
   ↓
5. 保存到 state.json
   ↓
6. 开始轮询
```

## 迭代路线图

### 方案一：极简 MVP（当前）

**目标**: 快速验证核心流程

**功能**:
- 轮询私聊消息
- `/命令` 执行 shell 命令
- 简单的自然语言（仅识别关键词）
- 动态切换安全模式
- 可切换输出格式
- 支持可复用（不硬编码用户 ID）

**时间估计**: 1-2 小时

### 方案二：增强版（后续迭代）

**目标**: 增加 LLM 自然语言理解

**新增功能**:
- 真正的自然语言理解
- 智能任务拆分
- 上下文记忆（多轮对话）
- 任务状态查询
- 调用 Claude Code agent 分工合作

### 方案三：完整版（长期愿景）

**目标**: 完整的任务管理系统

**新增功能**:
- 任务排队
- 任务取消
- 任务进度跟踪
- 历史记录查询
- 插件扩展

## 扩展点（为方案二、三预留）

| 扩展点 | 说明 | 哪个方案用 |
|--------|------|-----------|
| `src/handlers/llm_parser.py` | LLM 自然语言解析 | 方案二 |
| `pending_tasks` 状态字段 | 任务队列 | 方案三 |
| `task_history` 状态字段 | 任务历史 | 方案三 |
| `pending_confirmation` 状态字段 | 等待确认的命令 | MVP（确认模式） |
| `src/executor.py` 的插件接口 | 自定义命令 | 方案三 |
| Web UI 接口 | 任务监控 | 方案三（可选） |
