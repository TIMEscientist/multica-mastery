# Module 06: Autopilots

## What are Autopilots?

Autopilots are automated task creators that run on a schedule. Think of them as cron jobs that create issues for your agents. The autopilot creates the issue, and the agent picks it up via the normal daemon polling loop — just like any manually created issue.

This separation means your agents don't need special scheduling logic. They just keep polling and working, and the autopilot ensures there's always a fresh issue waiting when the schedule fires.

## Creating an Autopilot

```bash
multica autopilot create \
  --title "Daily Code Review" \
  --mode create_issue \
  --agent "Architect" \
  --description "Review all commits from the past 24 hours. Check for: security issues, performance regressions, and code style violations. Summarize findings in a report." \
  --priority medium
```

### Key flags

| Flag | Purpose |
|------|---------|
| `--title` | Human-readable name for the autopilot |
| `--mode create_issue` | **Required.** Currently the only mode. Creates an issue each time the autopilot fires. |
| `--agent` | Which agent will be assigned the created issue |
| `--description` | The prompt sent to the agent when the issue is created. Write this like a task description. |
| `--priority` | Priority of the created issue (low, medium, high, critical) |

## Adding Schedule Triggers

After creating an autopilot, attach a schedule trigger:

```bash
multica autopilot trigger-add <autopilot-id> --schedule "0 9 * * *"
```

The schedule uses standard 5-field cron syntax: **minute hour day-of-month month day-of-week**

### Cron Pattern Examples

| Pattern | Meaning |
|---------|---------|
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * 1-5` | Weekdays at 9:00 AM |
| `*/30 * * * *` | Every 30 minutes |
| `0 */6 * * *` | Every 6 hours |
| `0 0 1 * *` | First of every month |

## Manual Trigger

To test an autopilot without waiting for the next scheduled run:

```bash
multica autopilot trigger <autopilot-id>
```

This creates one issue immediately. Use it to verify your autopilot is configured correctly before relying on the schedule.

## Execution History

Check past runs of an autopilot:

```bash
multica autopilot runs <autopilot-id>
```

This shows each time the autopilot fired, whether the issue was created successfully, and links to the resulting issues.

## Common Pitfalls

- **`--mode create_issue` is required.** There is no `run_only` mode yet. The autopilot always creates an issue.
- **Description is the agent prompt.** Write it like a task description the agent will follow. Vague descriptions lead to vague results.
- **Autopilots create issues, not executions.** The agent still needs to be idle to pick up the created issue. If the agent is busy, the issue queues until the agent is free.
- **Cron is server-side.** The schedule runs on Multica Cloud (UTC timezone), not your local machine. Your daemon just needs to be online to pick up the created issues.

## Summary

Autopilots bridge the gap between scheduling and execution. You define *what* to do and *when*, and Multica handles creating the issues on time. Your agents keep doing what they already do — poll, pick up issues, and work on them.