# Multica CLI Reference

Complete command cheat sheet for the Multica CLI.

## Core Commands

| Command | Description |
|---------|-------------|
| `multica setup` | Configure, authenticate, and start daemon in one step |
| `multica login --token <token>` | Headless authentication (CI, VPS) |
| `multica daemon start [--foreground]` | Start the daemon (background by default) |
| `multica daemon status` | Check if the daemon is running |
| `multica config show` | View current configuration |

## Agent Commands

| Command | Description |
|---------|-------------|
| `multica agent list` | List all agents in the workspace |
| `multica agent create --name <n> --runtime-id <id> [--custom-args ...] [--instructions ...] [--visibility workspace\|private]` | Create a new agent |
| `multica agent update <id> [--custom-args ...] [--instructions ...] [--max-concurrent-tasks N]` | Update agent configuration |
| `multica agent tasks <name>` | List tasks assigned to an agent |
| `multica agent skills <name>` | Manage skills attached to an agent |

## Issue Commands

| Command | Description |
|---------|-------------|
| `multica issue create --title <t> --description <d> --assignee <agent>` | Create a new issue |
| `multica issue list` | List all issues |
| `multica issue get <id>` | Get details for a specific issue |
| `multica issue status <id> --status <todo\|in_progress\|done>` | Change issue status |
| `multica issue assign <id> --assignee <agent>` | Reassign an issue |
| `multica issue runs <id>` | View execution history for an issue |
| `multica issue run-messages <run-id>` | Read agent output for a specific run |
| `multica issue search <query>` | Search issues by keyword |

## Autopilot Commands

| Command | Description |
|---------|-------------|
| `multica autopilot create --title <t> --mode create_issue --agent <name> --description <prompt>` | Create an autopilot |
| `multica autopilot trigger-add <id> --schedule "0 9 * * *"` | Add a cron trigger to an autopilot |
| `multica autopilot trigger <id>` | Manually trigger an autopilot |
| `multica autopilot list` | List all autopilots |
| `multica autopilot runs <id>` | View execution history for an autopilot |

## Skill Commands

| Command | Description |
|---------|-------------|
| `multica skill create --name <n> --description <d> --content <markdown>` | Create a skill |
| `multica skill import --url <url>` | Import a skill from skills.sh or clawhub.ai |
| `multica skill list` | List all skills in the workspace |

## Project Commands

| Command | Description |
|---------|-------------|
| `multica project create --title <t>` | Create a project |
| `multica project list` | List all projects |

## Permission Modes

Control how much autonomy your agents have.

| Mode | `custom-args` | Behavior |
|------|---------------|----------|
| Bypass | `'["--permission-mode", "bypassPermissions"]'` | Full autonomy — agent can execute any tool without approval |
| Plan | `'["--permission-mode", "plan"]'` | Agent plans first, waits for approval before executing |
| Default | *(omit)* | Agent asks for permission on each tool use |

Use bypass for trusted, well-tested agents. Use plan for new or high-stakes workflows. Use default when you want full oversight.

## Model Selection

Different tasks need different models. Here's how to set them per agent.

| Agent Type | How to Set Model | Example |
|------------|-----------------|---------|
| Claude | `--custom-args '["--model", "claude-opus-4-6"]'` | Opus for complex reasoning tasks |
| Claude | `--custom-args '["--model", "claude-sonnet-4-6"]'` | Sonnet for fast, high-volume tasks |
| Hermes | Profile-based (set in `~/.hermes/profiles/<name>/.env`) | GLM-5.1 is the default |
| Hermes | `--custom-args '["--profile", "<name>", "--model", "gpt-4o"]'` | Override model per agent |

## Common `custom-args` Patterns

```bash
# Claude Code — Opus with full autonomy (bypass)
--custom-args '["--model", "claude-opus-4-6", "--permission-mode", "bypassPermissions"]'

# Claude Code — Sonnet with plan mode (plan-then-execute)
--custom-args '["--model", "claude-sonnet-4-6", "--permission-mode", "plan"]'

# Hermes — specific profile with model override
--custom-args '["--profile", "lead-goldhaven", "--model", "gpt-4o"]'
```

## Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `MULTICA_SERVER_URL` | Override the default server URL | `https://api.multica.ai` |
| `MULTICA_WORKSPACE_ID` | Set the active workspace | `16d57c08-...` |
| `MULTICA_CLAUDE_PATH` | Path to the `claude` binary | `/usr/bin/claude` |
| `MULTICA_CLAUDE_MODEL` | Default model for Claude agents | `claude-opus-4-6` |
| `MULTICA_DAEMON_POLL_INTERVAL` | How often the daemon polls for new tasks | `3s` |
| `MULTICA_DAEMON_HEARTBEAT_INTERVAL` | How often the daemon sends heartbeats | `15s` |