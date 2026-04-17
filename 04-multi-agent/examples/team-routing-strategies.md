# Task Routing Strategies

## Strategy 1: By Expertise

| Task Type | Agent | Model | Mode |
|-----------|-------|-------|------|
| Architecture design | Architect (Claude) | Opus | plan |
| Code review | Reviewer (Claude) | Opus | plan |
| Quick bug fix | Fixer (Claude) | Sonnet | bypass |
| File processing | Worker (Hermes) | GLM-5.1 | profile |
| Data migration | Migrator (Hermes) | GLM-5.1 | profile |

## Strategy 2: By Risk Level

| Risk | Agent | Mode | Why |
|------|-------|------|-----|
| High (prod deploy) | Architect (Claude) | plan | Human reviews before executing |
| Medium (feature branch) | Dev (Claude) | default | Per-tool approval |
| Low (test files) | Worker (Hermes) | bypass | No approval needed |

## Strategy 3: By Workload

1. Check which agents are busy: `multica agent tasks <name>`
2. Assign to the least busy agent of the right type
3. If all busy, task queues until an agent is free

## Strategy 4: By Cost

| Budget | Approach |
|--------|----------|
| Unlimited | Opus for everything |
| Moderate | Opus for design/review, Sonnet for implementation |
| Tight | Sonnet for most, GLM-5.1 for routine tasks |