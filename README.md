# claude-feishu

通过飞书机器人与终端 Claude Code 进行双向交互。

## 功能

- 🤖 轮询飞书私聊消息
- ⌨️ 支持 `/命令` 执行 shell 命令
- 💬 简单的自然语言关键词识别
- 🔒 三种安全模式（信任/白名单/确认）
- 📝 可切换输出格式（简洁/详细）
- ⚙️ 可配置轮询间隔

## 快速开始

### 前置要求

- Python 3.7+
- lark-cli（已配置好）

### 安装和运行

```bash
# 克隆项目
git clone <repo-url>
cd claude-feishu

# 首次运行（会引导配置）
python feishu_listener.py
```

## 使用说明

### 系统命令

```
/mode <trust|whitelist|confirm>  - 切换安全模式
/output <concise|detailed>       - 切换输出格式
/poll <seconds>                   - 修改轮询间隔
/help                             - 显示帮助
/status                           - 显示当前状态
```

### 任务命令

```
/run <command>                    - 执行 shell 命令
/read <file>                      - 读取文件
/git <command>                    - Git 操作
```

### 自然语言（关键词识别）

- "执行 xxx" → `/run xxx`
- "读取 xxx" → `/read xxx`
- "git status" → `/git status`
- "切换到信任模式" → `/mode trust`

## 安全模式

| 模式 | 说明 |
|------|------|
| `trust` | 完全信任，执行任何命令 |
| `whitelist` | 只允许白名单命令（默认） |
| `confirm` | 每次执行前都需要确认 |

## 项目结构

```
claude-feishu/
├── README.md           # 本文件
├── CLAUDE.md           # 全局要求
├── .gitignore
├── requirements.txt
├── feishu_listener.py  # 主程序
├── data/
│   └── state.json      # 状态文件（gitignore）
└── docs/
    └── superpowers/
        ├── specs/      # 设计文档
        └── plans/      # 实现计划
```

## 迭代路线

- **v1.0 (MVP)**: 当前版本，核心功能
- **v2.0 (增强版)**: LLM 自然语言理解，Claude Code 集成
- **v3.0 (完整版)**: 任务队列，任务管理系统

## License

MIT
