# Module 01: Install & Connect

Welcome to Multica Mastery. This module gets you from zero to a running daemon connected to Multica Cloud.

---

## What is Multica?

Multica is a **managed agents platform** — one dashboard for all your AI agents. Instead of juggling multiple terminals and CLI tools, you manage Claude, Hermes, Codex, and other agent CLIs from a single web interface.

### How it works

Multica uses a **cloud + local daemon** architecture:

- **Multica Cloud** — hosted by Multica. Provides the web UI, REST API, and WebSocket server.
- **multica daemon** — runs locally on your machine. Connects to Cloud via WebSocket, auto-detects agent CLIs on your PATH, and orchestrates work.

Key concepts:

| Concept | What it is |
|---------|------------|
| **Runtime** | An auto-detected CLI provider (Claude, Hermes, Codex, etc.) |
| **Agent** | A workspace-level entity you create and configure |
| **Issue** | A task you assign to an agent |

### Architecture

```
┌─────────────────────────┐
│     Multica Cloud        │
│  Web UI + REST API + WS │
└───────────┬─────────────┘
            │ wss://
┌───────────┼─────────────┐
│  Your Machine            │
│  ┌─────────────────┐    │
│  │ multica daemon  │    │
│  │  ├─ Claude agent│    │
│  │  └─ Hermes agent│    │
│  └─────────────────┘    │
└─────────────────────────┘
```

The daemon opens a persistent WebSocket to Cloud. When you create an issue in the web UI, Cloud dispatches it to your daemon, which hands it to the appropriate agent CLI. Results flow back through the same connection.

---

## Installing the CLI

### Via install script (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash
```

This downloads the latest binary for your platform and places it at:

- `~/.local/bin/multica` (default, no sudo needed)
- `/usr/local/bin/multica` (if run with sudo)

### Verify installation

```bash
multica --version
```

You should see a version number (e.g., `0.2.5`).

---

## Authentication

### With a browser (desktop)

```bash
multica setup
```

This opens your browser for an OAuth flow. Authorize the app and return to your terminal — you're authenticated.

### Headless (VPS / remote server)

On a server without a browser, use a personal access token:

1. Visit https://multica.ai/login from your local machine
2. Generate a personal access token
3. Run:

```bash
multica login --token <your-personal-access-token>
```

**Token-based auth is recommended for servers** — it survives reboots and doesn't require interactive browser access.

---

## Starting the Daemon

```bash
multica daemon start
```

This starts the daemon as a background process. The daemon:

1. Connects to Multica Cloud via WebSocket
2. Scans your PATH for supported agent CLIs
3. Registers each detected CLI as a runtime
4. Begins accepting issue dispatches

### Foreground mode

```bash
multica daemon start --foreground
```

Useful for debugging or for systemd service definitions where you want the process in the foreground.

---

## Verifying the Connection

### Check detected runtimes

```bash
multica runtime list
```

Shows each detected CLI and its connection status. Example output:

```
NAME             STATUS   VERSION
Claude (my-laptop)  online   1.0.3
Hermes (my-laptop) online   0.9.1
```

### Check daemon status

```bash
multica daemon status
```

Shows whether the daemon process is running, its PID, and uptime.

### Check configuration

```bash
multica config show
```

Displays your config file path, server URL, and workspace ID.

---

## Common Pitfalls

### Systemd PATH issue

**Problem:** When running the daemon under systemd, agent CLIs installed in `~/.local/bin` are not detected.

**Why:** systemd's default PATH is `/usr/local/bin:/usr/bin:/bin`. It does not include `~/.local/bin`.

**Fix:** Create or edit `~/.multica/env` and add:

```
PATH=/home/<you>/.local/bin:/usr/local/bin:/usr/bin:/bin
```

Then restart the daemon:

```bash
multica daemon start
# or: sudo systemctl restart multica-daemon
```

### OAuth on headless VPS

**Problem:** `multica setup` tries to open a browser, which doesn't exist on a headless server.

**Fix:** Use token-based auth instead:

```bash
multica login --token <your-personal-access-token>
```

### Multiple CLIs not all detected

**Problem:** You have both Claude and Hermes installed, but `runtime list` only shows one.

**Fix:** Verify each CLI is on your PATH:

```bash
which claude
which hermes
```

If one is missing, either add its directory to your PATH or specify it in `~/.multica/env` using the `MULTICA_CLAUDE_PATH` or `MULTICA_HERMES_PATH` environment variables.

---

## Next Steps

Once your daemon is running and all runtimes show `online`, you're ready for [Module 02: Agents & Issues](../02-agents-issues/).

Head to [EXERCISES.md](./EXERCISES.md) for hands-on practice, or check [CHECKLIST.md](./CHECKLIST.md) for a verification checklist.