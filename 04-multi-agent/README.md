# Module 04: Multi-Agent Workflows

## Claude Code vs Hermes — When to Use Which

| Aspect | Claude Code | Hermes |
|--------|-------------|--------|
| **Strength** | Complex reasoning, code generation, debugging | High-throughput routine tasks, monitoring, data processing |
| **Models** | Opus, Sonnet, Haiku | GLM-5.1 (default), configurable |
| **Cost** | Higher per-token | Lower per-token |
| **Permission modes** | bypass/plan/default (CLI flags) | Profile-based config |
| **Best for** | Architecture, refactoring, code review | Batch operations, file processing, scheduled checks |
| **Concurrency** | 1 task default, configurable via `--max-concurrent-tasks` | Profile-dependent |

## Multiple Agents on One Runtime

You can create N agents on the same runtime. Each agent gets its own name, instructions, and custom-args. This means you can specialize agents without needing separate runtime instances.

**Example use cases:**
- One Claude agent for code review (Opus + plan mode), another for quick fixes (Sonnet + bypass)
- One Hermes agent for file processing (profile: streaming), another for data migration (profile: stellargate)
- A team of three: Architect (Opus), Implementer (Sonnet), Reviewer (Opus + plan mode)

The key insight: the runtime is just the execution environment. Agents are the specialized workers that run on it.

## Hermes Profiles

Hermes uses profiles to define agent behavior. Each profile has its own config, env, and model settings.

- Profile is set via `--custom-args '["--profile", "<name>"]'`
- Profiles live in `~/.hermes/profiles/<name>/`
- A profile controls: which model to use, what tools are available, environment variables, and permission rules

Common profiles you might encounter:
- `lead-goldhaven` — general-purpose implementation
- `stellargate` — data processing and migration
- `streaming` — real-time monitoring and event handling

When creating a Hermes agent, always specify a profile. Without one, Hermes uses its default configuration, which may not match your intent.

## Task Routing Strategies

### Strategy 1: By Expertise

Route tasks to the agent whose specialty matches the work.

| Task Type | Agent | Model | Mode |
|-----------|-------|-------|------|
| Architecture design | Architect (Claude) | Opus | plan |
| Code review | Reviewer (Claude) | Opus | plan |
| Implementation | Implementer (Claude) | Sonnet | default |
| Batch file processing | Worker (Hermes) | GLM-5.1 | profile |

### Strategy 2: By Risk Level

Route tasks based on the consequence of getting them wrong.

| Risk Level | Agent | Mode | Why |
|------------|-------|------|-----|
| High (prod deploy) | Architect (Claude) | plan | Human reviews before executing |
| Medium (feature branch) | Dev (Claude) | default | Per-tool approval |
| Low (test files) | Worker (Hermes) | bypass | No approval needed |

### Strategy 3: By Workload

Check which agents are busy before assigning work.

1. Check current tasks: `multica agent tasks <name>`
2. Assign to the least busy agent of the right type
3. If all agents of a type are busy, the task queues until one is free

This prevents overloading one agent while others sit idle.

### Strategy 4: By Cost

| Budget | Approach |
|--------|----------|
| Unlimited | Opus for everything |
| Moderate | Opus for design/review, Sonnet for implementation |
| Tight | Sonnet for most, GLM-5.1 for routine tasks |

## Common Pitfalls

### Hermes Runtime Queuing

All Hermes agents share one Hermes runtime process. If agent A is running, agent B waits. They do **not** parallelize. This means creating 5 Hermes agents does not give you 5x throughput — it gives you 5 named queues that execute one at a time.

If you need parallel Hermes execution, you need separate Hermes runtime instances.

### Default Concurrency

Claude Code defaults to 1 concurrent task per agent. Set `--max-concurrent-tasks` higher if you want an agent to handle multiple tasks simultaneously.

```bash
multica agent create \
  --name "Worker" \
  --runtime-id <RUNTIME_ID> \
  --max-concurrent-tasks 3 \
  --visibility workspace
```

### Agent Name Collisions

Two agents cannot have the same name in a workspace. If you try to create an agent with a name that already exists, the command will fail. Choose descriptive, unique names.

**Good names:** `Architect`, `Reviewer-Opus`, `Hermes-Impl-1`
**Bad names:** `agent`, `worker`, `test` (too generic, likely to collide)

## Creating a Multi-Agent Team

Here is the typical workflow for setting up a team:

1. **List your runtimes** — `multica runtime list` to see what you have
2. **Create specialized agents** — one per role, with appropriate models and modes
3. **Verify the team** — `multica agent list` to confirm all agents are visible
4. **Route tasks** — assign issues to the right agent based on the strategies above
5. **Monitor workloads** — `multica agent tasks <name>` to check distribution

## Next Steps

Complete the exercises in `EXERCISES.md` to practice creating and routing tasks to a multi-agent team. Use the checklist in `CHECKLIST.md` to track your progress.