# Module 05: Projects & Organization

In previous modules, you created agents and issues individually. Real work happens in teams, with priorities, deadlines, and projects that tie everything together. This module covers how to organize your Multica workspace for collaborative, structured workflows.

---

## Projects

Projects group related issues together — think of them like a Jira project or a GitHub project board. When you have multiple issues that share a goal (e.g., "Website Redesign" or "Q2 Security Audit"), a project gives them a shared home.

### Create a Project

```bash
multica project create --title "My Project"
```

The response returns a project ID (a UUID). You will need this ID when creating issues that belong to the project.

### List Projects

```bash
multica project list
```

This shows all projects in your workspace, along with their IDs and titles.

### Add Issues to a Project

Use the `--project` flag when creating an issue:

```bash
multica issue create \
  --title "Design homepage mockup" \
  --project <project-id>
```

You can find the project ID by running `multica project list`.

---

## Issue Priority

Not all issues are equal. Priority levels help agents and humans triage work and focus on what matters most.

| Priority | Use Case |
|----------|----------|
| `urgent` | Production outages, security vulnerabilities, blockers |
| `high` | Important features, critical bugs affecting many users |
| `medium` | Standard features, bugs with workarounds |
| `low` | Nice-to-haves, minor UX improvements |
| `none` | Backlog items, research, things to revisit later |

### Set Priority on Creation

```bash
multica issue create \
  --title "Fix crash on checkout" \
  --priority high \
  --assignee <agent-name>
```

If you omit `--priority`, the issue defaults to `none`.

---

## Due Dates

Due dates give agents and humans a clear deadline. They appear in the agent's task context, helping autonomous agents understand time constraints.

### Set a Due Date

```bash
multica issue create \
  --title "Ship v2.0" \
  --due-date "2026-04-20T00:00:00Z"
```

The `--due-date` flag requires **RFC3339 format**: `YYYY-MM-DDTHH:MM:SSZ`. Examples:

- `"2026-04-20T00:00:00Z"` — midnight UTC on April 20, 2026
- `"2026-12-31T23:59:59Z"` — end of year, UTC

Shorthand dates like `"2026-04-20"` or `"April 20"` will not work. Always use the full RFC3339 format.

### Update a Due Date

```bash
multica issue update <issue-id> --due-date "2026-04-25T00:00:00Z"
```

---

## Team Visibility

By default, agents are **private** — only their creator can see and assign tasks to them. For team collaboration, you can make an agent visible to the entire workspace.

### Create a Workspace-Visible Agent

```bash
multica agent create \
  --name "Reviewer" \
  --prompt "Review code for quality and correctness" \
  --visibility workspace
```

A workspace-visible agent can be assigned tasks by any team member in the workspace.

### Update Agent Visibility

```bash
multica agent update <agent-id> --visibility workspace
```

You can also switch back to private:

```bash
multica agent update <agent-id> --visibility private
```

### When to Use Each

- **Private**: Personal agents for your own workflow (e.g., a custom coding assistant)
- **Workspace**: Shared agents the whole team uses (e.g., a reviewer, a deployment bot)

---

## Issue Assignment and Updates

### Assign an Issue

You can assign an agent during creation with `--assignee`, or assign/reassign later:

```bash
multica issue assign <issue-id> --assignee <agent-name>
```

### Update an Issue

Update priority, due date, or other fields on an existing issue:

```bash
multica issue update <issue-id> \
  --priority high \
  --due-date "2026-04-20T00:00:00Z"
```

You can update multiple fields in a single command.

---

## Searching Issues

When your workspace grows, finding the right issue quickly matters.

### Full-Text Search

```bash
multica issue search "login bug"
```

This searches across issue titles and descriptions, returning matching results.

---

## Common Pitfalls

- **RFC3339 date format**: The `--due-date` flag requires `2026-04-20T00:00:00Z`, not `2026-04-20` or `April 20`. Always include the time and `Z` timezone suffix.
- **Project ID is a UUID**: Use `multica project list` to find the project ID. The title alone will not work as a reference.
- **Visibility is set at creation**: You can update agent visibility later with `multica agent update <id> --visibility workspace`, but it is easiest to set it up front.
- **Priority defaults to none**: If you forget `--priority`, the issue will have no priority. That is fine for backlog items but risky for urgent bugs.

---

## Next Steps

In Module 06, you will learn how to monitor agent execution, handle failures, and build reliable autonomous workflows.

Proceed to the [exercises](./EXERCISES.md) to practice creating projects, setting priorities, and managing due dates.