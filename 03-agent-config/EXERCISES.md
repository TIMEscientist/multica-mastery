# Module 03 Exercises: Agent Configuration

## Exercise 3.1: Create a Bypass Mode Agent

**Goal:** Create a fully autonomous Claude Code agent.

- [ ] **Step 1:** Get your Claude runtime ID
  ```bash
  multica runtime list
  ```
  Copy the runtime ID for the Claude provider.

- [ ] **Step 2:** Create the agent
  ```bash
  multica agent create \
    --name "Auto-Coder" \
    --runtime-id <YOUR_CLAUDE_RUNTIME_ID> \
    --custom-args '["--model", "claude-sonnet-4-6", "--permission-mode", "bypassPermissions"]' \
    --instructions "You are an autonomous coding agent. Write clean, tested code. Always commit your changes." \
    --max-concurrent-tasks 3 \
    --visibility workspace
  ```

- [ ] **Step 3:** Verify the agent
  ```bash
  multica agent list
  ```
  Expected: "Auto-Coder" appears

- [ ] **Step 4:** Assign a test task
  ```bash
  multica issue create \
    --title "Test bypass mode" \
    --description "Create a Python script at /tmp/autocoder_test.py that prints the current timestamp." \
    --assignee "Auto-Coder"
  ```

- [ ] **Step 5:** Watch — the agent should start immediately without asking for approval
  Check: `multica issue list` — status should go to `in_progress` quickly, then `done`

## Exercise 3.2: Create a Plan Mode Agent

**Goal:** Create an agent that plans before executing.

- [ ] **Step 1:** Create the agent
  ```bash
  multica agent create \
    --name "Planner" \
    --runtime-id <YOUR_CLAUDE_RUNTIME_ID> \
    --custom-args '["--model", "claude-opus-4-6", "--permission-mode", "plan"]' \
    --instructions "You plan software changes. Always analyze the codebase before proposing changes."
  ```

- [ ] **Step 2:** Assign a task
  ```bash
  multica issue create \
    --title "Test plan mode" \
    --description "Review the code in /tmp/ and suggest improvements." \
    --assignee "Planner"
  ```

- [ ] **Step 3:** Observe the difference — the agent should present a plan before executing

## Exercise 3.3: Change an Agent's Model

**Goal:** Update an existing agent's configuration.

- [ ] **Step 1:** Update Auto-Coder to use Opus
  ```bash
  multica agent update <auto-coder-id> \
    --custom-args '["--model", "claude-opus-4-6", "--permission-mode", "bypassPermissions"]'
  ```
  Note: you must include ALL custom-args, not just the one you're changing. The update replaces the entire custom-args value.

- [ ] **Step 2:** Verify the update
  ```bash
  multica agent get <auto-coder-id>
  ```

## Exercise 3.4: Add Custom Instructions

**Goal:** Shape agent behavior with instructions.

- [ ] **Step 1:** Add instructions to an existing agent
  ```bash
  multica agent update <agent-id> \
    --instructions "You are a security-focused code reviewer. Always check for: SQL injection, XSS, CSRF, and insecure deserialization. Flag any issues found."
  ```

- [ ] **Step 2:** Assign a security review task
  ```bash
  multica issue create \
    --title "Security review" \
    --description "Review the Python code in /tmp/ for security vulnerabilities." \
    --assignee <agent-name>
  ```

- [ ] **Step 3:** Observe how instructions shape the agent's approach

**Cleanup:** You can archive test agents with `multica agent archive <id>` if you don't want them in your workspace.