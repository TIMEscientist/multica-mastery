# Multica Mastery — Zero to Production with Multi-Agent AI Orchestration

> Learn to manage AI agents at scale — from first install to production-grade deployment

## Course Overview

This hands-on course teaches you everything you need to run Multica, the multi-agent AI orchestration platform, from your first `multica setup` to a hardened production deployment with systemd, watchdog, and auto-remediation.

| Module | Title | What You'll Learn |
|--------|-------|-------------------|
| 01 | Install & Connect | Set up Multica CLI, authenticate, start daemon |
| 02 | Your First Task | Create issues, assign to agents, monitor lifecycle |
| 03 | Agent Configuration | Permission modes, model selection, instructions |
| 04 | Multi-Agent Workflows | Route tasks strategically across agent types |
| 05 | Projects & Organization | Group work, set priorities, manage teams |
| 06 | Autopilots | Automate task creation with schedules |
| 07 | Skills | Reusable prompt templates for agents |
| 08 | Production Operations | Systemd, watchdog, auto-remediation |

## Prerequisites

- **OS**: Linux or macOS
- **Network**: Internet connection (for CLI install, API calls, and package fetches)
- **Agent CLI**: At least one supported agent runtime installed — Claude Code, Hermes, Codex, or any Multica-compatible agent

## Quick Start

Get running in 5 minutes → [QUICKSTART.md](QUICKSTART.md)

## Module Walkthrough

### [Module 01 — Install & Connect](01-install-connect/README.md)
Get the Multica CLI on your machine, authenticate with your workspace, and start the daemon. By the end you'll have a running agent connected to the platform.

### [Module 02 — Your First Task](02-first-task/README.md)
Create an issue, assign it to your agent, and watch it move through the lifecycle from `todo` to `in_progress` to `done`. Understand task runs and agent output.

### [Module 03 — Agent Configuration](03-agent-config/README.md)
Go beyond defaults. Configure permission modes (bypass, plan, default), select models per agent, set custom instructions, and tune concurrency limits.

### [Module 04 — Multi-Agent Workflows](04-multi-agent/README.md)
Stop treating agents as interchangeable. Learn to route tasks to the right agent type — lead agents for planning, worker agents for execution, specialist agents for domain work.

### [Module 05 — Projects & Organization](05-projects/README.md)
Scale beyond ad-hoc task creation. Group work into projects, set priorities, organize teams, and keep multiple workstreams from colliding.

### [Module 06 — Autopilots](06-autopilots/README.md)
Automate repetitive task creation with autopilots and cron triggers. Let the platform generate issues on schedule so your agents are never idle.

### [Module 07 — Skills](07-skills/README.md)
Build reusable prompt templates that give agents consistent, high-quality instructions. Import community skills or write your own.

### [Module 08 — Production Operations](08-production/README.md)
Harden your setup. Run the daemon under systemd with automatic restarts. Add a watchdog for health checks and auto-remediation for when things break at 3 AM.

## CLI Reference

Full command cheat sheet → [REFERENCE.md](REFERENCE.md)

## Contributing

PRs are welcome. Open an issue for questions, bugs, or suggestions.

## License

[MIT](LICENSE)

## Credits

Built from a real production setup — Claude Code + 6 Hermes agents on VPS with systemd, watchdog, and auto-remediate.