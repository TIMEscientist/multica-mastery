# Module 08: Production Operations

You've built agents, defined workflows, and tested locally. Now it's time to run Multica like a production service — reliable, monitored, and self-healing.

---

## Systemd Service

Running the daemon as a systemd service gives you:

- **Auto-start on boot** — no manual intervention after reboot
- **Auto-restart on crash** — systemd brings it back within seconds
- **Proper logging** — all output captured by journalctl, no log rotation needed

The key flag is `--foreground`. By default, the daemon forks into the background. Systemd needs the process to stay in the foreground so it can track its lifecycle.

### Unit File

```ini
[Unit]
Description=Multica Agent Daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
ExecStart=/usr/local/bin/multica daemon start --foreground
Restart=always
RestartSec=5
Environment=HOME=/home/ubuntu
EnvironmentFile=/home/ubuntu/.multica/env

[Install]
WantedBy=multi-user.target
```

Place this at `/etc/systemd/system/multica-daemon.service`, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl enable multica-daemon
sudo systemctl start multica-daemon
```

---

## Environment File

The env file holds configuration that shouldn't be hardcoded into the service unit — and secrets that shouldn't be world-readable.

```
PATH=/home/ubuntu/.local/bin:/usr/local/bin:/usr/bin:/bin
MULTICA_CLAUDE_PATH=/usr/bin/claude
MULTICA_CLAUDE_MODEL=claude-opus-4-6
MULTICA_DAEMON_POLL_INTERVAL=3s
MULTICA_DAEMON_HEARTBEAT_INTERVAL=15s
```

**Permissions:** `chmod 600 ~/.multica/env` — this file contains auth tokens. If it's world-readable, any user on the system can steal your credentials.

**Key details:**

- **systemd EnvironmentFile doesn't support variable expansion.** `PATH=$HOME/.local/bin:$PATH` will not work. Use literal paths.
- **Include PATH** so the daemon can find all agent CLIs. systemd's default PATH is minimal (`/usr/local/bin:/usr/bin:/bin`). If `hermes` is installed in `~/.local/bin`, the daemon won't find it unless you add that path here.

---

## Health Checks (Watchdog)

A watchdog script checks three things:

1. **Daemon process alive** — `systemctl is-active multica-daemon`
2. **Cloud connection** — `multica daemon status` shows "running"
3. **Agent count** — `multica agent list` shows expected agents

The watchdog returns exit codes only:

- `0` = healthy
- `1` = unhealthy

The caller (your cron job or `health-watchdog.sh`) handles remediation based on this exit code.

---

## Auto-Remediate Pattern

When a health check fails:

1. **Restart the service:** `systemctl restart multica-daemon`
2. **Wait 5 seconds** for it to come up
3. **Check if it recovered:** `systemctl is-active multica-daemon`
4. **If still down after 3 attempts** — send an alert email
5. **1-hour TTL between alert emails** — prevents spam during sustained outages

### The Double-Remediation Pitfall

This is the most common production bug. If your watchdog script calls `try_remediate_or_alert` internally, AND the caller also calls it when the watchdog exits non-zero, you get **two restart attempts per failure cycle**. This means:

- The 3-attempt escalation threshold is actually hit after 1.5 failures
- You get alert emails when only 2 real failures occurred
- The log shows confusing double-restarts

**Fix:** The watchdog returns exit codes only. The caller handles all remediation.

---

## Connectivity Test

```bash
multica runtime ping <runtime-id>
```

This sends a ping through the daemon's WebSocket connection to the specified runtime. It times out after 60 seconds if the daemon can't reach the runtime — useful for diagnosing network issues without waiting for a task to fail.

---

## Logs

```bash
journalctl -u multica-daemon --no-pager -n 50    # last 50 lines
journalctl -u multica-daemon --since "5 min ago" # recent logs
journalctl -u multica-daemon -f                  # follow live
```

All daemon output (stdout and stderr) is captured by journald. No need for separate log files or logrotate.

---

## Troubleshooting

| Problem | Check | Fix |
|---------|-------|-----|
| Runtime offline | `multica runtime list` | Restart daemon; check PATH in env file |
| Auth token expired | journalctl shows 401 | Re-auth: `multica login --token <new-token>` |
| WebSocket disconnected | journalctl shows connection errors | Check internet; daemon auto-reconnects |
| Hermes not detected | `runtime list` missing Hermes | Add `~/.local/bin` to PATH in env file |
| High memory | `systemctl status multica-daemon` | Normal peak ~140MB, settles to ~50MB |
| Double remediation | Two restart attempts per cycle | Remove `try_remediate_or_alert` from watchdog script |

---

## Resource Impact

| Resource | Typical Usage |
|----------|--------------|
| RAM | ~50MB steady, ~140MB peak |
| CPU | Negligible (polls every 3s) |
| Disk | ~100MB (CLI + logs + workspaces) |
| Network | WebSocket keepalive + task polling |

The daemon is lightweight. It spends most of its time idle, polling for tasks every 3 seconds (configurable via `MULTICA_DAEMON_POLL_INTERVAL`). Memory spikes during active task execution settle back down once the task completes.

---

## Common Pitfalls

- **Double-remediation:** If your watchdog script calls remediate AND the caller also calls remediate, you get 2 restart attempts per failure cycle. This masks the 3-attempt escalation threshold. Fix: watchdog returns exit codes only; caller handles remediation.

- **Env file permissions:** `chmod 600 ~/.multica/env` — it contains auth tokens that shouldn't be world-readable.

- **systemd PATH:** systemd's default PATH is minimal. Always add your custom paths to the env file.

- **EnvironmentFile doesn't expand variables:** `PATH=$HOME/.local/bin:$PATH` won't work. Use literal paths.

---

## Next Steps

You now have a production-ready Multica setup. The daemon starts on boot, restarts on crash, and is monitored by a watchdog that can auto-remediate failures.

Continue to the exercises to set this up yourself.