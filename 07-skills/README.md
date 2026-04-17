# Module 07: Skills

## What are Skills?

Skills are reusable knowledge and prompt templates that you attach to agents. Think of them as reference manuals your agents can consult while working. Instead of repeating the same instructions in every issue or task, you define a skill once and any agent in your workspace can use it.

Key characteristics:
- **Workspace-scoped** — all agents in the workspace can access all skills
- **Markdown-based** — skill content is written as instructions, checklists, or reference docs
- **Reusable** — define once, assign to any agent that needs it

## Creating a Skill

Use `multica skill create` to define a new skill. The `--content` field accepts markdown text that becomes the agent's reference material:

```bash
multica skill create \
  --name "code-review-checklist" \
  --description "Comprehensive code review checklist for security and quality" \
  --content "## Code Review Checklist

Before approving any PR, verify:

### Security
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities (sanitize all user input)
- [ ] No hardcoded secrets or credentials
- [ ] Proper authentication and authorization checks

### Quality
- [ ] Code follows project style guide
- [ ] Functions are under 30 lines
- [ ] No magic numbers (use constants)
- [ ] Error handling is comprehensive

### Testing
- [ ] Unit tests cover new functionality
- [ ] Edge cases are tested
- [ ] No test skips without justification"
```

### Skill Content Format

Write skill content as markdown — the same way you'd write a checklist or reference document. Good skill content is:
- **Instructional** — write it as directions the agent can follow
- **Focused** — one skill covers one domain (security review, git conventions, deployment steps)
- **Structured** — use headings, lists, and checklists for clarity

Avoid writing skill content like code. The agent reads it as a guide, not as a program.

## Importing Skills

You can import skills from external sources instead of writing them from scratch:

```bash
multica skill import --url https://skills.sh/code-review-checklist
```

Import supports two domains only:
- `skills.sh` — the official multica skill registry
- `clawhub.ai` — the community skill marketplace

Attempting to import from any other domain will fail. This restriction ensures skill content comes from trusted sources.

## Assigning Skills to Agents

Once a skill exists in your workspace, assign it to an agent:

```bash
multica agent skills <agent-name>
```

This opens an interactive prompt where you select which skills to attach. The agent will then consult those skills when working on assigned tasks.

For example, if you assign a "code-review-checklist" skill to your Architect agent, any code review task it receives will be evaluated against that checklist.

## Managing Skills

List all skills in your workspace:

```bash
multica skill list
```

View details of a specific skill:

```bash
multica skill get <skill-name>
```

Delete a skill you no longer need:

```bash
multica skill delete <skill-name>
```

## Common Pitfalls

- **Skill content is markdown**: Write it like a checklist or reference doc, not like code. The agent reads it as instructions to follow.
- **Skills are workspace-scoped**: All agents can access all skills. There is no per-agent skill isolation.
- **Import URL restrictions**: Only `skills.sh` and `clawhub.ai` domains are supported. You cannot import from arbitrary URLs.
- **One skill = one domain**: Keep skills focused. A "code-review-checklist" skill should cover code review, not also deployment procedures. Create separate skills for separate concerns.

## Next Steps

Proceed to `EXERCISES.md` for hands-on practice creating, assigning, and importing skills.
