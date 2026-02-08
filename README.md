# ollama-cli

A Claude Code-like CLI tool powered by [Ollama](https://ollama.ai). Chat with local LLMs that can read, write, edit files, run commands, and explore your codebase — all with an approval workflow to keep you in control.

## Features

- **Interactive chat** with any Ollama model (streaming responses)
- **8 built-in tools** the model can use: read/write/edit files, glob/grep search, list directories, run shell commands, create directories
- **Approval workflow** — destructive operations (write, edit, bash) show a preview (diff, syntax-highlighted content, command) and require confirmation (Yes / No / Always)
- **Project awareness** — auto-detects project type, includes directory tree and README in the system prompt
- **Model management** — list, switch, and download models from within the CLI
- **Telegram notifications** — get notified on your Android phone when a task completes
- **Remote Ollama support** — connect to an Ollama server on any machine in your network
- **Persistent config** — server URL, model, and notification settings saved to `~/.ollama-cli/config.json`
- **Command history** — input history persisted across sessions

## Requirements

- Python 3.10+
- [Ollama](https://ollama.ai) running locally or on a network-accessible machine
- A model with tool/function calling support (e.g. `qwen2.5`, `llama3.1`, `mistral`)

## Installation

```bash
# Clone or download the project
cd ollama-cli

# Install
pip install .

# Or install in development mode (requires pip >= 21.3)
pip install -e .
```

## Quick Start

```bash
# Start the CLI (first run launches the setup wizard)
ollama-cli

# Or run directly
python -m ollama_cli
```

On first run, the setup wizard will:
1. Ask for your Ollama server URL (default: `http://localhost:11434`)
2. Test the connection
3. List available models (or offer to download one)
4. Let you select a default model
5. Set the working directory

## Usage

### Chat

Just type your message and press Enter. The model can use tools to interact with your filesystem:

```
You> list the files in this project
You> read main.py and explain what it does
You> create a hello.py file with a hello world program
You> run python hello.py
You> find all TODO comments in the codebase
```

### Multiline Input

Press **Esc+Enter** to insert a newline. Press **Enter** to submit.

### Slash Commands

| Command | Description |
|---------|-------------|
| `/help` | Show available commands |
| `/model <name>` | Switch model (no arg = list available) |
| `/models` | List all local models with details |
| `/pull <name>` | Download a new model |
| `/cd <path>` | Change working directory |
| `/clear` | Clear conversation history |
| `/reset` | Reset approval permissions |
| `/notify` | Toggle Telegram notifications on/off |
| `/notify setup` | Configure Telegram bot notifications |
| `/notify test` | Send a test notification |
| `/exit` | Exit the application |

## Tools

The model has access to these tools during chat:

| Tool | Approval | Description |
|------|----------|-------------|
| `read_file` | No | Read file contents with line numbers |
| `glob_search` | No | Find files by glob pattern (`**/*.py`) |
| `grep_search` | No | Regex search across file contents |
| `list_directory` | No | List directory entries |
| `write_file` | **Yes** | Create or overwrite a file |
| `edit_file` | **Yes** | Find-and-replace edit (unique match required) |
| `bash_execute` | **Yes** | Run a shell command (120s timeout) |
| `create_directory` | **Yes** | Create a directory |

### Approval Workflow

When the model wants to perform a destructive operation, you'll see a preview:

- **write_file** — syntax-highlighted file content
- **edit_file** — colored unified diff (red = removed, green = added)
- **bash_execute** — the command to be run

You choose:
- **Y** (Yes) — approve this one operation
- **N** (No) — deny; the model is told and can try an alternative
- **A** (Always) — auto-approve this tool type for the rest of the session

## Telegram Notifications

Get notified on your phone when the model finishes processing:

1. Open Telegram, message **@BotFather**, send `/newbot` to create a bot
2. Copy the bot token
3. Send any message to your new bot
4. In ollama-cli, run `/notify setup` and paste the token
5. Your chat ID is auto-detected and a test notification is sent

Each completed response sends a message like:

```
ollama-cli task complete

Model: qwen2.5:7b
Duration: 12.3s
Query: analyse the project and create a CONTEXT.md...
```

## Remote Ollama

To connect to Ollama on another machine in your network:

1. On the remote machine, start Ollama with: `OLLAMA_HOST=0.0.0.0 ollama serve`
2. In ollama-cli setup (or `~/.ollama-cli/config.json`), set the URL to `http://<remote-ip>:11434`

## Configuration

Config is stored at `~/.ollama-cli/config.json`:

```json
{
  "ollama_url": "http://localhost:11434",
  "default_model": "qwen2.5:7b",
  "working_directory": "/home/user/projects/myapp",
  "telegram_bot_token": "",
  "telegram_chat_id": "",
  "notifications_enabled": false
}
```

Delete this file to re-run the setup wizard.

## Project Structure

```
ollama_cli/
  __init__.py          # Version
  __main__.py          # python -m support
  main.py              # REPL loop, slash commands, startup
  config.py            # Config load/save/wizard
  ollama_client.py     # Async Ollama REST API client
  chat.py              # Chat session, streaming, tool loop
  tools.py             # Tool JSON schemas for Ollama
  tool_executor.py     # Tool dispatch + approval gate
  file_ops.py          # File operation implementations
  approval.py          # Approval UI (preview + Y/N/A)
  notify.py            # Telegram Bot notifications
  system_prompt.py     # Dynamic system prompt builder
  ui.py                # Rich console, theme, formatting
```

## License

MIT
