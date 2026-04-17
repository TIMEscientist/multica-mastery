# Module 04 Exercises: Multi-Agent Workflows

## Exercise 4.1: Build a 3-Agent Team

**Goal:** Create a team with different agent types and specialties.

- [ ] **Step 1:** Get your runtime IDs
  ```bash
  multica runtime list
  ```
  Note the Claude runtime ID and Hermes runtime ID.

- [ ] **Step 2:** Create a Claude Code architect agent
  ```bash
  multica agent create \
    --name "Architect" \
    --runtime-id <CLAUDE_RUNTIME_ID> \
    --custom-args '["--model", "claude-opus-4-6", "--permission-mode", "plan"]' \
    --instructions "You design software architecture. Always produce a plan before implementation. Consider security, performance, and maintainability." \
    --max-concurrent-tasks 1 \
    --visibility workspace
  ```

- [ ] **Step 3:** Create two Hermes agents with different profiles
  ```bash
  # If you have Hermes profiles, use them:
  multica agent create \
    --name "Hermes-Impl-1" \
    --runtime-id <HERMES_RUNTIME_ID> \
    --custom-args '["--profile", "lead-goldhaven"]' \
    --visibility workspace

  multica agent create \
    --name "Hermes-Impl-2" \
    --runtime-id <HERMES_RUNTIME_ID> \
    --custom-args '["--profile", "stellargate"]' \
    --visibility workspace
  ```
  If you don't have Hermes profiles, create two Claude agents instead with different models.

- [ ] **Step 4:** Verify your team
  ```bash
  multica agent list
  ```
  Expected: Architect, Hermes-Impl-1, Hermes-Impl-2 all visible

## Exercise 4.2: Route Tasks Strategically

**Goal:** Assign the right task to the right agent.

- [ ] **Step 1:** Architecture task → Architect
  ```bash
  multica issue create \
    --title "Design REST API" \
    --description "Design a REST API for a todo app. Define endpoints, data models, and error handling strategy. Output a design document." \
    --assignee "Architect"
  ```

- [ ] **Step 2:** Implementation task → Hermes agent
  ```bash
  multica issue create \
    --title "Implement health endpoint" \
    --description "Implement a /health endpoint that returns {\"status\": \"ok\", \"timestamp\": <now>} as JSON." \
    --assignee "Hermes-Impl-1"
  ```

- [ ] **Step 3:** Check workloads
  ```bash
  multica agent tasks "Architect"
  multica agent tasks "Hermes-Impl-1"
  ```

- [ ] **Step 4:** Observe — Architect should plan first, Hermes should start immediately

**Cleanup:** Archive test agents if not needed: `multica agent archive <id>`