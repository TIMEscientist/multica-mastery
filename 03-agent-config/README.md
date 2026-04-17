# Module 03: Agent Configuration

## Agents vs Runtimes

Before creating agents, understand the distinction:

- **Runtime** = auto-detected CLI provider (one per installed CLI, e.g., Claude, Hermes)
- **Agent** = workspace-level entity you create, linked to a runtime
- One runtime can power multiple agents (e.g., 3 Claude agents with different configs)
- You configure agents, not runtimes

Think of it this way: the runtime is the engine, the agent is the car. You can put the same engine in a sedan, a truck, or a sports car — each configured for a different purpose.

## Creating an Agent

```bash
multica agent create \
  --name "My-Agent" \
  --runtime-id <RUNTIME_ID> \
  --visibility workspace
```

Get the runtime ID from `multica runtime list`. Each installed CLI provider (Claude Code, Hermes, etc.) will appear as a separate runtime.

## Permission Modes (3 Levels)

| Mode | Flag | Behavior | When to Use |
|------|------|----------|------------|
| **Bypass** | `--custom-args '["--permission-mode", "bypassPermissions"]'` | Full autonomy — agent runs tools without asking | Trusted automation, production pipelines, CI/CD |
| **Plan** | `--custom-args '["--permission-mode", "plan"]'` | Agent plans first, shows what it would do, waits for your approval | Exploratory work, risky changes, unfamiliar codebases |
| **Default** | *(no custom-args needed)* | Agent asks for your approval on each tool use | Interactive sessions, debugging, when you want control |

Permission modes are a Claude Code CLI concept. Hermes agents use their profile config for equivalent behavior.

**When to choose which mode:**

- **Bypass**: You trust the agent completely. Use for CI/CD pipelines, automated refactors, or tasks where human review happens after execution.
- **Plan**: You want oversight without micromanagement. The agent shows you its plan, you approve or modify, then it executes.
- **Default**: You want full control. Every tool invocation requires your explicit approval. Best for debugging or exploring unfamiliar code.

## Model Selection

### Claude Agents

```bash
# Use Opus for complex reasoning
--custom-args '["--model", "claude-opus-4-6"]'

# Use Sonnet for speed and cost efficiency
--custom-args '["--model", "claude-sonnet-4-6"]'
```

### Hermes Agents

```bash
# Hermes uses the model configured in its profile (~/.hermes/profiles/<name>/.env)
# Default is typically GLM-5.1
# Override per-agent:
--custom-args '["--profile", "lead-goldhaven", "--model", "gpt-4o"]'
```

### When to Use Which Model

- **Opus**: Complex architecture, multi-file refactors, debugging subtle bugs, code review
- **Sonnet**: Quick fixes, boilerplate generation, documentation, straightforward tasks
- **GLM-5.1** (Hermes default): Cost-effective for routine tasks, monitoring, data processing

Model choice is one of the biggest levers for cost vs. quality. Don't default to Opus for everything — Sonnet handles most tasks well at a fraction of the cost. Reserve Opus for tasks that genuinely need deep reasoning.

## Agent Instructions

```bash
multica agent update <id> \
  --instructions "You are a senior backend engineer. Always write tests first. Prefer Go for new services. Never use global variables."
```

Instructions are prepended to the agent's system prompt. They shape how the agent thinks and behaves. Keep them concise (2-4 sentences).

**Tips for effective instructions:**

- Be specific about preferences ("Prefer Go" not "Use good languages")
- Include constraints ("Never use global variables" not "Avoid bad patterns")
- Set the persona briefly ("senior backend engineer" not a paragraph of backstory)
- Focus on project-specific rules the agent wouldn't know from its default training

## Custom Args

- Format: JSON array of strings
- `'["--flag1", "value1", "--flag2", "value2"]'`
- Common mistake: writing `"--flag value"` as one string instead of `"--flag", "value"` as two

Each flag and its value must be separate elements in the JSON array. Think of it like `execvp` argument arrays — the CLI parses each element as a separate token.

## Runtime Config

- Format: JSON object
- `'{"model": "claude-opus-4-6"}'`
- Use for structured settings; `--custom-args` is more flexible

Runtime config is useful when you have structured configuration that maps cleanly to key-value pairs. For most use cases, `--custom-args` is preferable because it supports any CLI flag.

## Concurrency

```bash
--max-concurrent-tasks 6  # default
--max-concurrent-tasks 1  # one task at a time (safer)
--max-concurrent-tasks 10 # high throughput
```

Concurrency controls how many tasks an agent can work on simultaneously. Lower values are safer (fewer resource conflicts), higher values improve throughput when tasks are independent.

## Visibility

- `private` (default) — only you can see and assign to this agent
- `workspace` — any team member can see and assign tasks

Choose `workspace` when you want team members to assign tasks to your agent. Choose `private` for personal agents or sensitive workflows.

## Common Pitfalls

- **JSON array syntax**: `--custom-args '["--model", "o3"]'` — note the JSON array, not `"--model o3"`. Each flag and value is a separate array element.

- **Runtime config JSON object**: `--runtime-config '{"model": "claude-opus-4-6"}'` — note the JSON object, not just the model name.

- **Permission mode is Claude-specific**: `--permission-mode` is a Claude Code CLI flag. Hermes agents have their own execution model based on profile config.

- **Instructions are prepended**: They go before the agent's default system prompt. Don't repeat information the agent already knows. Focus on project-specific rules and preferences.

- **Custom args are replaced, not merged**: When you update an agent's `--custom-args`, the entire value is replaced. If you want to add a flag, you must include all the previous flags too.

- **One runtime, many agents**: Don't create a new runtime for each agent. Reuse existing runtimes and differentiate agents through instructions, custom args, and model selection.