# Claude-Feishu 全局要求

## 项目概述

这是一个通过飞书机器人与终端 Claude Code 进行双向交互的项目。

## 开发原则

1. **迭代开发**: 先做 MVP，验证后再迭代到增强版和完整版
2. **可复用性**: 不要硬编码用户 ID，支持多用户
3. **模块化设计**: 代码要分离，为未来扩展预留接口
4. **Git 协作**: 合理使用 Git，清晰的 commit message
5. **Agent 分工**: 可以使用 Agent 工具并行完成任务

## 项目结构

```
claude-feishu/
├── CLAUDE.md           # 本文件（全局要求）
├── README.md
├── .gitignore
├── requirements.txt
├── feishu_listener.py  # MVP 主入口
├── src/                # 方案二、三的模块（预留）
├── data/
│   └── state.json      # 状态文件（gitignore）
├── config/
└── docs/
    └── superpowers/
        └── specs/      # 设计文档
```

## 安全规则

- 默认使用白名单模式
- 危险操作前要确认
- 不要提交敏感信息到 Git

## 技术栈

- Python 3.x
- lark-cli（已配置好）
- Git（用于版本控制）
- Agent 工具（用于分工协作）

## MVP 阶段的简化

- 先把所有代码放在 `feishu_listener.py` 一个文件里
- 后面方案二、三再拆分到 `src/` 目录
