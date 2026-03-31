# Claude-Feishu MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a minimal viable product that lets users send commands from Feishu to execute terminal tasks.

**Architecture:** Single-file Python script that uses lark-cli for message polling/sending, with JSON state persistence.

**Tech Stack:** Python 3.x, lark-cli, subprocess, json

---

## File Structure

| File | Purpose |
|------|---------|
| `.gitignore` | Ignore state files, virtualenv, etc. |
| `requirements.txt` | Python dependencies (minimal) |
| `README.md` | Project documentation and usage |
| `CLAUDE.md` | Global requirements (already created) |
| `feishu_listener.py` | Main listener script (all MVP logic in one file) |
| `data/state.json` | State persistence (gitignored) |

---

## Task 1: Project Setup and Gitignore

**Files:**
- Create: `.gitignore`
- Create: `requirements.txt`
- Modify: `README.md`

- [ ] **Step 1: Create .gitignore**

```gitignore
# State files
data/state.json
data/*.json

# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db
```

- [ ] **Step 2: Create requirements.txt**

```txt
# No external dependencies needed for MVP
# We use Python standard library only
```

- [ ] **Step 3: Update README.md**

```markdown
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
```

- [ ] **Step 4: Commit**

```bash
git add .gitignore requirements.txt README.md
git commit -m "feat: setup project structure and documentation"
```

---

## Task 2: State Management Module

**Files:**
- Modify: `feishu_listener.py` (create the full file)

- [ ] **Step 1: Create feishu_listener.py with state management**

```python
#!/usr/bin/env python3
"""
Claude-Feishu: 通过飞书机器人与终端 Claude Code 进行双向交互
"""

import json
import os
import sys
import time
import subprocess
import shlex
from datetime import datetime
from pathlib import Path

# ==================== Configuration ====================

DATA_DIR = Path(__file__).parent / "data"
STATE_FILE = DATA_DIR / "state.json"

DEFAULT_STATE = {
    "last_processed_id": None,
    "last_processed_time": None,
    "security_mode": "whitelist",
    "output_mode": "detailed",
    "allowed_users": [],
    "admin_user": None,
    "config": {
        "poll_interval": 2,
    },
    "pending_confirmation": None,
    "pending_tasks": [],
    "task_history": [],
}

WHITELIST = [
    # Git
    "git status", "git log", "git diff", "git add", "git commit",
    "git push", "git pull", "git checkout", "git branch",
    # File operations (read-only)
    "cat", "ls", "pwd", "find", "grep", "head", "tail", "tree",
    # Project related
    "npm", "yarn", "pnpm", "python", "pip",
    # System info
    "whoami", "hostname", "date", "echo",
    # Claude Code related (reserved)
    "claude",
]

# ==================== State Management ====================

def ensure_data_dir():
    """Ensure data directory exists"""
    DATA_DIR.mkdir(exist_ok=True)


def load_state():
    """Load state from file, or create default if not exists"""
    ensure_data_dir()
    if STATE_FILE.exists():
        with open(STATE_FILE, "r", encoding="utf-8") as f:
            return {**DEFAULT_STATE, **json.load(f)}
    return DEFAULT_STATE.copy()


def save_state(state):
    """Save state to file"""
    ensure_data_dir()
    with open(STATE_FILE, "w", encoding="utf-8") as f:
        json.dump(state, f, ensure_ascii=False, indent=2)


# ==================== Lark CLI Wrappers ====================

def run_lark_cli(args, capture_output=True):
    """Run lark-cli command and return output"""
    cmd = ["lark-cli"] + args
    try:
        result = subprocess.run(
            cmd,
            capture_output=capture_output,
            text=True,
            timeout=30
        )
        return result.returncode, result.stdout, result.stderr
    except subprocess.TimeoutExpired:
        return 1, "", "Timeout"
    except Exception as e:
        return 1, "", str(e)


def get_lark_config():
    """Get current lark-cli config"""
    code, stdout, stderr = run_lark_cli(["config", "show"])
    if code == 0:
        try:
            return json.loads(stdout)
        except json.JSONDecodeError:
            pass
    return None


def get_chat_messages(user_id, start_time=None):
    """Get messages from chat with user"""
    args = ["im", "+chat-messages-list", "--user-id", user_id, "--sort", "asc", "--format", "json"]
    if start_time:
        args.extend(["--start", start_time])
    code, stdout, stderr = run_lark_cli(args)
    if code == 0:
        try:
            return json.loads(stdout)
        except json.JSONDecodeError:
            pass
    return None


def send_message(user_id, text):
    """Send message to user"""
    args = ["im", "+messages-send", "--as", "bot", "--user-id", user_id, "--text", text]
    code, stdout, stderr = run_lark_cli(args, capture_output=False)
    return code == 0


# ==================== Command Execution ====================

def is_command_whitelisted(command):
    """Check if command is in whitelist"""
    cmd_parts = shlex.split(command)
    if not cmd_parts:
        return False
    base_cmd = cmd_parts[0]
    # Check full commands first
    for allowed in WHITELIST:
        allowed_parts = allowed.split()
        if len(allowed_parts) <= len(cmd_parts):
            if cmd_parts[:len(allowed_parts)] == allowed_parts:
                return True
    # Check base command
    return base_cmd in [w.split()[0] for w in WHITELIST]


def execute_command(command):
    """Execute a shell command and return result"""
    start_time = time.time()
    try:
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            timeout=300
        )
        elapsed = time.time() - start_time
        return {
            "success": True,
            "stdout": result.stdout,
            "stderr": result.stderr,
            "exit_code": result.returncode,
            "elapsed": elapsed,
        }
    except subprocess.TimeoutExpired:
        return {
            "success": False,
            "error": "Command timed out after 5 minutes",
            "elapsed": 300,
        }
    except Exception as e:
        return {
            "success": False,
            "error": str(e),
            "elapsed": time.time() - start_time,
        }


# ==================== Output Formatting ====================

def format_concise_result(command, result):
    """Format result in concise mode"""
    if not result.get("success"):
        return f"✗ 命令执行失败\n错误: {result.get('error', 'Unknown error')}"
    output = result.get("stdout", "") or result.get("stderr", "")
    if result.get("exit_code", 0) != 0:
        return f"✗ 命令退出码: {result.get('exit_code')}\n输出:\n{output[-500:]}"
    if not output.strip():
        return "✓ 命令执行成功（无输出）"
    return f"✓ 命令执行成功\n输出:\n{output[-1000:]}"


def format_detailed_result(command, result):
    """Format result in detailed mode"""
    lines = []
    lines.append("═" * 40)
    lines.append(f"命令: {command}")
    if "elapsed" in result:
        lines.append(f"耗时: {result['elapsed']:.2f}s")
    if "exit_code" in result:
        lines.append(f"退出码: {result['exit_code']}")
    lines.append("═" * 40)
    if not result.get("success"):
        lines.append(f"错误: {result.get('error', 'Unknown error')}")
    else:
        stdout = result.get("stdout", "")
        stderr = result.get("stderr", "")
        if stdout:
            lines.append("输出:")
            lines.append(stdout)
        if stderr:
            lines.append("错误输出:")
            lines.append(stderr)
        if not stdout and not stderr:
            lines.append("(无输出)")
    lines.append("═" * 40)
    return "\n".join(lines)


def format_result(command, result, output_mode):
    """Format result based on output mode"""
    if output_mode == "concise":
        return format_concise_result(command, result)
    return format_detailed_result(command, result)


# ==================== Message Parsing ====================

def parse_natural_language(text):
    """Parse natural language to command (simple keyword matching)"""
    text = text.strip()
    lower_text = text.lower()

    # Mode switching
    if "信任模式" in lower_text or "trust mode" in lower_text:
        return "/mode trust"
    if "白名单模式" in lower_text or "whitelist mode" in lower_text:
        return "/mode whitelist"
    if "确认模式" in lower_text or "confirm mode" in lower_text:
        return "/mode confirm"

    # Output mode
    if "简洁模式" in lower_text or "concise mode" in lower_text:
        return "/output concise"
    if "详细模式" in lower_text or "detailed mode" in lower_text:
        return "/output detailed"

    # Help and status
    if lower_text in ["帮助", "help", "?"]:
        return "/help"
    if lower_text in ["状态", "status"]:
        return "/status"

    # Git commands
    if text.lower().startswith("git "):
        return f"/{text}"

    # Read file
    if "读取" in text and "文件" in text:
        # Try to extract filename
        parts = text.split()
        for i, part in enumerate(parts):
            if part in ["读取", "读"] and i + 1 < len(parts):
                return f"/read {parts[i+1]}"

    # Execute command
    if "执行" in text or "运行" in text or "run" in lower_text:
        # Try to extract command
        if "执行" in text:
            cmd = text.split("执行", 1)[-1].strip()
            if cmd:
                return f"/run {cmd}"
        if "运行" in text:
            cmd = text.split("运行", 1)[-1].strip()
            if cmd:
                return f"/run {cmd}"

    # Default: treat as /run if it looks like a command
    if text and not text.startswith("/"):
        # Check if it might be a command
        if any(text.lower().startswith(cmd + " ") or text.lower() == cmd
               for cmd in ["ls", "cat", "pwd", "git", "echo", "whoami"]):
            return f"/run {text}"

    return None


def parse_message(text):
    """Parse incoming message"""
    text = text.strip()
    if text.startswith("/"):
        return text
    # Try natural language parsing
    parsed = parse_natural_language(text)
    if parsed:
        return parsed
    return None


# ==================== System Commands ====================

def get_help_text():
    """Get help text"""
    return """🤖 Claude-Feishu 帮助

系统命令:
  /mode <trust|whitelist|confirm>  - 切换安全模式
  /output <concise|detailed>       - 切换输出格式
  /poll <seconds>                   - 修改轮询间隔
  /help                             - 显示帮助
  /status                           - 显示当前状态

任务命令:
  /run <command>                    - 执行 shell 命令
  /read <file>                      - 读取文件
  /git <command>                    - Git 操作

安全模式:
  trust      - 完全信任，执行任何命令
  whitelist  - 只允许白名单命令（默认）
  confirm    - 每次执行前都需要确认
"""


def get_status_text(state):
    """Get status text"""
    lines = ["🤖 Claude-Feishu 状态"]
    lines.append("")
    lines.append(f"安全模式: {state['security_mode']}")
    lines.append(f"输出模式: {state['output_mode']}")
    lines.append(f"轮询间隔: {state['config']['poll_interval']}s")
    lines.append(f"授权用户数: {len(state['allowed_users'])}")
    if state['last_processed_id']:
        lines.append(f"最后处理消息: {state['last_processed_id']}")
    if state['last_processed_time']:
        lines.append(f"最后处理时间: {state['last_processed_time']}")
    return "\n".join(lines)


# ==================== Main Logic ====================

def process_system_command(command, state):
    """Process system command and return (response_text, new_state, should_execute)"""
    parts = command.split(maxsplit=1)
    cmd = parts[0]
    arg = parts[1] if len(parts) > 1 else ""

    if cmd == "/help":
        return get_help_text(), state, False

    if cmd == "/status":
        return get_status_text(state), state, False

    if cmd == "/mode":
        if arg in ["trust", "whitelist", "confirm"]:
            state["security_mode"] = arg
            return f"✓ 安全模式已切换为: {arg}", state, False
        return f"✗ 无效的安全模式: {arg} (可选: trust, whitelist, confirm)", state, False

    if cmd == "/output":
        if arg in ["concise", "detailed"]:
            state["output_mode"] = arg
            return f"✓ 输出模式已切换为: {arg}", state, False
        return f"✗ 无效的输出模式: {arg} (可选: concise, detailed)", state, False

    if cmd == "/poll":
        try:
            interval = int(arg)
            if 1 <= interval <= 60:
                state["config"]["poll_interval"] = interval
                return f"✓ 轮询间隔已设置为: {interval}s", state, False
            return "✗ 轮询间隔必须在 1-60 秒之间", state, False
        except ValueError:
            return "✗ 无效的间隔时间（请输入数字）", state, False

    return None, state, True


def process_task_command(command, state):
    """Process task command and return (command_to_execute, response_text)"""
    parts = command.split(maxsplit=1)
    cmd = parts[0]
    arg = parts[1] if len(parts) > 1 else ""

    if cmd == "/run":
        if not arg:
            return None, "✗ 请指定要执行的命令"
        return arg, None

    if cmd == "/read":
        if not arg:
            return None, "✗ 请指定要读取的文件"
        return f"cat {shlex.quote(arg)}", None

    if cmd == "/git":
        if not arg:
            return None, "✗ 请指定 git 命令"
        return f"git {arg}", None

    return None, f"✗ 未知命令: {cmd}"


def check_security(command, state):
    """Check security before executing command. Returns (allowed, response)"""
    mode = state["security_mode"]

    if mode == "trust":
        return True, None

    if mode == "whitelist":
        if is_command_whitelisted(command):
            return True, None
        return False, f"✗ 命令不在白名单中（当前模式: whitelist）\n如需执行，请切换到 trust 模式: /mode trust"

    if mode == "confirm":
        return False, {"needs_confirm": True, "command": command}

    return False, "✗ 未知的安全模式"


# ==================== Initialization ====================

def initialize_config():
    """Initialize configuration on first run"""
    print("=" * 50)
    print("  Claude-Feishu 初始化")
    print("=" * 50)
    print()

    # Check lark-cli config
    print("检查 lark-cli 配置...")
    config = get_lark_config()
    if not config:
        print("✗ 无法获取 lark-cli 配置")
        print("请先运行: lark-cli config init")
        return None

    print(f"✓ 应用 ID: {config.get('appId')}")
    print(f"✓ 品牌: {config.get('brand')}")

    # Get users from config
    users = config.get("users", {})
    if not users:
        print("✗ 没有找到配置的用户")
        return None

    # Show users and let admin choose
    print()
    print("发现以下用户:")
    user_list = list(users.items())
    for i, (name, user_id) in enumerate(user_list, 1):
        print(f"  {i}. {name} ({user_id})")

    print()
    choice = input("请选择要监听的用户编号 [1]: ").strip()
    if not choice:
        choice = "1"

    try:
        idx = int(choice) - 1
        if idx < 0 or idx >= len(user_list):
            print("✗ 无效的选择")
            return None
    except ValueError:
        print("✗ 无效的选择")
        return None

    selected_name, selected_id = user_list[idx]

    # Ask if only listen to this user
    print()
    only_listen = input(f"是否只监听与 {selected_name} 的私聊？[Y/n]: ").strip().lower()
    if not only_listen or only_listen in ["y", "yes"]:
        allowed_users = [selected_id]
    else:
        allowed_users = [uid for _, uid in user_list]

    # Create state
    state = DEFAULT_STATE.copy()
    state["allowed_users"] = allowed_users
    state["admin_user"] = selected_id

    print()
    print("保存配置...")
    save_state(state)

    print()
    print("✓ 初始化完成！")
    print(f"  授权用户: {len(allowed_users)} 人")
    print(f"  管理员: {selected_name}")
    print()
    return state


# ==================== Main Loop ====================

def main():
    """Main entry point"""
    # Load or initialize state
    state = load_state()
    if not state.get("allowed_users"):
        state = initialize_config()
        if not state:
            return 1

    print("=" * 50)
    print("  Claude-Feishu 已启动")
    print("=" * 50)
    print()
    print(f"安全模式: {state['security_mode']}")
    print(f"输出模式: {state['output_mode']}")
    print(f"轮询间隔: {state['config']['poll_interval']}s")
    print()
    print("按 Ctrl+C 停止")
    print()

    last_user_id = state.get("admin_user") or state.get("allowed_users", [None])[0]

    try:
        while True:
            poll_interval = state["config"]["poll_interval"]

            # Poll messages for each allowed user
            for user_id in state["allowed_users"]:
                # Get start time from last processed time
                start_time = state.get("last_processed_time")

                # Fetch messages
                messages_data = get_chat_messages(user_id, start_time)
                if not messages_data:
                    continue

                messages = messages_data.get("messages", [])
                if not messages:
                    continue

                for msg in messages:
                    msg_id = msg.get("message_id")
                    if not msg_id:
                        continue

                    # Skip already processed messages
                    if state.get("last_processed_id") and msg_id <= state["last_processed_id"]:
                        continue

                    # Skip bot's own messages
                    sender = msg.get("sender", {})
                    sender_id = sender.get("id", "")
                    if not sender_id or sender_id not in state["allowed_users"]:
                        continue

                    # Skip deleted messages
                    if msg.get("deleted"):
                        continue

                    # Parse message content
                    msg_type = msg.get("msg_type")
                    if msg_type != "text":
                        continue

                    content = msg.get("content", {})
                    text = content.get("text", "").strip()
                    if not text:
                        continue

                    print(f"[{datetime.now().strftime('%H:%M:%S')}] 收到消息: {text[:50]}...")

                    # Check for pending confirmation
                    if state.get("pending_confirmation"):
                        pending = state["pending_confirmation"]
                        if text.lower() in ["yes", "y", "确认", "是"]:
                            # Execute the pending command
                            command = pending["command"]
                            result = execute_command(command)
                            response = format_result(command, result, state["output_mode"])
                            send_message(user_id, response)
                            state["pending_confirmation"] = None
                        else:
                            send_message(user_id, "✗ 已取消执行")
                            state["pending_confirmation"] = None
                        # Update state
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    # Parse message
                    parsed_cmd = parse_message(text)
                    if not parsed_cmd:
                        send_message(user_id, "🤔 未理解你的意思，请输入 /help 查看帮助")
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    # Process system command
                    response, new_state, should_continue = process_system_command(parsed_cmd, state)
                    state = new_state
                    if response:
                        send_message(user_id, response)
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    if not should_continue:
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    # Process task command
                    cmd_to_execute, error_response = process_task_command(parsed_cmd, state)
                    if error_response:
                        send_message(user_id, error_response)
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    if not cmd_to_execute:
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    # Security check
                    allowed, security_response = check_security(cmd_to_execute, state)
                    if isinstance(security_response, dict) and security_response.get("needs_confirm"):
                        state["pending_confirmation"] = {"command": cmd_to_execute}
                        send_message(user_id, f"⚠️ 请确认执行命令: {cmd_to_execute}\n回复 'yes' 或 '确认' 执行")
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    if not allowed:
                        send_message(user_id, security_response)
                        state["last_processed_id"] = msg_id
                        state["last_processed_time"] = msg.get("create_time")
                        save_state(state)
                        continue

                    # Execute command
                    print(f"[{datetime.now().strftime('%H:%M:%S')}] 执行: {cmd_to_execute}")
                    result = execute_command(cmd_to_execute)
                    response = format_result(cmd_to_execute, result, state["output_mode"])
                    send_message(user_id, response)

                    # Update state
                    state["last_processed_id"] = msg_id
                    state["last_processed_time"] = msg.get("create_time")
                    save_state(state)

            # Sleep
            time.sleep(poll_interval)

    except KeyboardInterrupt:
        print()
        print("再见！")
        return 0

    return 0


if __name__ == "__main__":
    sys.exit(main())
```

- [ ] **Step 2: Make script executable**

```bash
chmod +x feishu_listener.py
```

- [ ] **Step 3: Commit**

```bash
git add feishu_listener.py
git commit -m "feat: implement core listener with state management"
```

---

## Task 3: Test and Verify Basic Flow

**Files:**
- Modify: `feishu_listener.py` (if needed)
- Test: manual testing

- [ ] **Step 1: Test lark-cli connectivity**

```bash
lark-cli config show
```

Expected: Shows current config with appId and users

- [ ] **Step 2: Create data directory and test state functions**

```bash
mkdir -p data
python3 -c "
from feishu_listener import load_state, save_state
state = load_state()
print('Default state loaded:', state.keys())
state['test'] = 'value'
save_state(state)
print('State saved')
state2 = load_state()
print('State reloaded, test value:', state2.get('test'))
"
```

Expected: State loads and saves correctly

- [ ] **Step 3: Test command whitelist function**

```bash
python3 -c "
from feishu_listener import is_command_whitelisted
test_cases = [
    ('git status', True),
    ('ls -la', True),
    ('rm -rf /', False),
    ('echo hello', True),
]
for cmd, expected in test_cases:
    result = is_command_whitelisted(cmd)
    status = '✓' if result == expected else '✗'
    print(f'{status} {cmd}: {result} (expected: {expected})')
"
```

Expected: All tests pass

- [ ] **Step 4: Commit any fixes**

```bash
git add feishu_listener.py
git commit -m "fix: address issues found during testing"
```

(Only if fixes were needed)

---

## Task 4: Final Integration Test

**Files:**
- Test: full end-to-end test

- [ ] **Step 1: Do a dry run of the listener (interrupt after 10 seconds)**

```bash
# In one terminal, run the listener but kill it after 10 seconds
timeout 10s python3 feishu_listener.py 2>&1 || true
```

Expected: Script starts and shows initialization or polling loop (no tracebacks)

- [ ] **Step 2: Test message parsing**

```bash
python3 -c "
from feishu_listener import parse_message
test_cases = [
    ('/help', '/help'),
    ('/mode trust', '/mode trust'),
    ('git status', '/git status'),
    ('执行 ls -la', '/run ls -la'),
    ('切换到信任模式', '/mode trust'),
    ('/output concise', '/output concise'),
]
for input_text, expected in test_cases:
    result = parse_message(input_text)
    status = '✓' if result == expected else '✗'
    print(f'{status} \"{input_text}\" -> \"{result}\" (expected: \"{expected}\")')
"
```

Expected: All parsing tests pass

- [ ] **Step 3: Test output formatting**

```bash
python3 -c "
from feishu_listener import format_result
result = {'success': True, 'stdout': 'hello world', 'stderr': '', 'exit_code': 0, 'elapsed': 0.1}
concise = format_result('echo hello', result, 'concise')
detailed = format_result('echo hello', result, 'detailed')
print('Concise:')
print(concise)
print()
print('Detailed:')
print(detailed)
"
```

Expected: Formatted output looks correct

- [ ] **Step 4: Commit final version**

```bash
git status
git add feishu_listener.py
git commit -m "feat: complete MVP implementation"
```

---

## Summary

When all tasks are complete, you will have:

1. ✅ Project structure with `.gitignore`, `requirements.txt`, updated `README.md`
2. ✅ Full `feishu_listener.py` implementing:
   - State management with JSON persistence
   - Lark CLI integration for message polling/sending
   - Command execution with security modes
   - Natural language keyword parsing
   - System commands (/mode, /output, /help, /status)
   - Task commands (/run, /read, /git)
3. ✅ Verified and tested code

**Next Steps After MVP:**
- v2.0: Add LLM natural language understanding (split into src/modules)
- v3.0: Add task queue and management system
