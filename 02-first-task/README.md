# Module 02: Your First Task

Now that Multica is installed and connected, it's time to put it to work. This module walks you through creating, assigning, and monitoring your first task.

---

## Issues = Tasks

In Multica, **issues** are the primary unit of work. Every task you want an agent to perform starts as an issue. You create it, assign it to an agent, and the agent executes it.

Issues follow a full lifecycle: `todo` → `in_progress` → `done`. The daemon handles the state transitions automatically — you just create the issue and monitor the progress.

---

## Creating an Issue

The `multica issue create` command is how you hand work to an agent:

```bash
multica issue create \
  --title "Fix login bug" \
  --description "The login button doesn't respond on mobile" \
  --assignee Claude-Code
```

Let's break down the flags:

- **`--title`** (required) — A short name for the task. This appears in issue listings and on the board UI. Keep it concise but descriptive.

- **`--description`** — The full prompt sent to the agent. This is where you write exactly what you want done. Be specific: include file paths, expected behavior, and any constraints. A vague description yields vague results; a clear description yields precise results.

- **`--assignee`** — The agent that will handle the task. This takes the agent name exactly as it appears in `multica agent list` (e.g., "Claude-Code", not "claude code"). You can also use the agent ID instead of the name.

Example — a well-written description:

```bash
multica issue create \
  --title "Add rate limiting to API" \
  --description "Add rate limiting middleware to the Express app in src/app.js. Limit each IP to 100 requests per minute. Return HTTP 429 when the limit is exceeded. Use the 'express-rate-limit' package." \
  --assignee Claude-Code
```

---

## Task Lifecycle

Every issue goes through a lifecycle:

1. **`todo`** — The issue has been created and is waiting for the daemon to poll it and assign it to an agent.

2. **`in_progress`** — The daemon has polled the issue, assigned it to the agent, and the agent is actively working on it.

3. **`done`** — The agent has completed the task.

4. **Other states:**
   - `cancelled` — You manually cancelled the issue before it was completed.
   - `backlog` — The issue exists but is not yet ready to be picked up.

The daemon polls every 3 seconds by default, so there is a brief delay between creating an issue and the agent starting work. You will typically see the transition from `todo` to `in_progress` within a few seconds.

---

## Monitoring

You have three ways to track what's happening:

### CLI: `multica issue list`

See all issues and their current status at a glance:

```bash
multica issue list
```

This returns a table with issue ID, title, status, and assignee. Use it to quickly check whether your task has been picked up or completed.

### Board UI: https://app.multica.ai

The web interface provides a visual board with real-time updates. You can see all issues in your workspace, filter by status, and click into any issue to see execution details and agent output. This is often faster than the CLI for getting an overview.

### Agent Output

To see what the agent actually did — the commands it ran, the files it modified, the reasoning it followed — use the runs commands:

```bash
# Get the run ID for an issue
multica issue runs <issue-id>

# View the detailed messages from a run
multica issue run-messages <run-id>
```

The `run-messages` output is the full transcript of the agent's work: tool calls, command outputs, and final results. This is invaluable for debugging when something goes wrong or verifying that the agent did what you asked.

---

## Issue Management

Beyond creating and monitoring, you can manage issues throughout their lifecycle:

```bash
# View full details of a specific issue
multica issue get <id>

# Manually change an issue's status
multica issue status <id> --status done

# Reassign an issue to a different agent
multica issue assign <id> --assignee <agent>

# Search for issues by title or description
multica issue search <query>
```

The `get` command shows everything: title, description, status, assignee, creation time, and links to runs. Use it when you need the full picture.

The `status` command lets you override the automatic lifecycle. Common uses: marking an issue as `cancelled` if you no longer need it, or setting an issue to `backlog` if it's not yet a priority.

The `search` command is handy when your workspace has many issues and you need to find a specific one quickly.

---

## Common Pitfalls

Be aware of these gotchas when working with issues:

- **Poll delay**: The daemon polls every 3 seconds by default. Tasks do not start instantly — there is a brief delay between creation and execution. If your issue is still `todo` after 10 seconds, check that the daemon is running.

- **Agent must be idle**: An agent can only pick up a new task when its current task is done. If you assign an issue to an agent that is already busy, the issue will stay in `todo` until the agent becomes available. Check with `multica agent list` — the agent's status should be `idle` before you assign work.

- **Assignee name must match exactly**: The `--assignee` flag uses the agent name exactly as it appears in `multica agent list`. "Claude-Code" is not the same as "claude code" or "claude-code". Always verify the name before assigning.

---

## Next Steps

In the exercises for this module, you will:

1. Create your first issue and watch an agent complete it
2. Explore the Board UI
3. Practice issue management commands

Head to [EXERCISES.md](./EXERCISES.md) to get started.