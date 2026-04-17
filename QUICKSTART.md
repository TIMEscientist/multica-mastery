# Quick Start — Running in 5 Minutes

This guide gets you from zero to a running agent with a completed task. No prerequisites beyond a shell and an internet connection.

## 1. Install the CLI

```bash
curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash
```

Verify:

```bash
multica --version
```

## 2. Authenticate

If you have a browser:

```bash
multica setup
```

Headless (CI, VPS, remote machines):

```bash
multica login --token <your-token>
```

Get your token from [app.multica.ai/settings/api-keys](https://app.multica.ai/settings/api-keys).

## 3. Start the Daemon

```bash
multica daemon start
```

The daemon runs in the background, polling for tasks assigned to your agents and reporting heartbeats to the platform.

To run in the foreground (useful for debugging):

```bash
multica daemon start --foreground
```

## 4. Verify Your Runtime

```bash
multica runtime list
```

You should see your agent runtime listed as `online`. If nothing appears, check that your agent CLI (Claude Code, Hermes, etc.) is installed and in your `PATH`.

## 5. Create Your First Task

```bash
multica issue create \
  --title "hello" \
  --description "Say hello world" \
  --assignee <your-agent-name>
```

Replace `<your-agent-name>` with the name of the agent you saw in `runtime list`.

## 6. Watch It Run

Open the dashboard: [app.multica.ai](https://app.multica.ai)

Or from the CLI:

```bash
multica issue list
```

Watch the status move from `todo` → `in_progress` → `done`. When it's done:

```bash
multica issue runs <issue-id>
multica issue run-messages <run-id>
```

---

That's it. You have a working Multica setup.

For the full course, start at [Module 01 — Install & Connect](01-install-connect/README.md).