# Module 02 Exercises: Your First Task

## Exercise 2.1: Create and Assign an Issue

**Goal:** Create a task and watch an agent complete it.

- [ ] **Step 1:** Check your agents
  ```bash
  multica agent list
  ```
  Note: you need at least one agent with status `idle`

- [ ] **Step 2:** Create a simple issue
  ```bash
  multica issue create \
    --title "Hello World Test" \
    --description "Create a file /tmp/hello.txt with the content 'Hello from Multica!' and confirm it was created." \
    --assignee Claude-Code
  ```
  Expected: JSON response with `status: "todo"` and an issue ID

- [ ] **Step 3:** Wait for the agent to pick it up (5-10 seconds)
  ```bash
  multica issue list
  ```
  Expected: issue status changed from `todo` to `in_progress`

- [ ] **Step 4:** Wait for completion (varies by task complexity)
  ```bash
  multica issue list
  ```
  Expected: issue status changed to `done`

- [ ] **Step 5:** View the agent's execution output
  ```bash
  # Get the run ID
  multica issue runs <your-issue-id>
  # View the messages
  multica issue run-messages <run-id>
  ```

- [ ] **Step 6:** Verify the result
  ```bash
  cat /tmp/hello.txt
  ```
  Expected: `Hello from Multica!`

## Exercise 2.2: Use the Board UI

**Goal:** Familiarize yourself with the web interface.

- [ ] **Step 1:** Visit https://app.multica.ai
- [ ] **Step 2:** Find your workspace and navigate to Issues
- [ ] **Step 3:** You should see the "Hello World Test" issue from Exercise 2.1
- [ ] **Step 4:** Click the issue to see execution details and agent output

## Exercise 2.3: Issue Management

**Goal:** Practice issue CRUD operations.

- [ ] **Step 1:** Create another issue
  ```bash
  multica issue create \
    --title "Second Test" \
    --description "List files in /tmp and report what you find." \
    --assignee Claude-Code
  ```

- [ ] **Step 2:** Search for issues
  ```bash
  multica issue search "Test"
  ```
  Expected: both your test issues appear

- [ ] **Step 3:** View issue details
  ```bash
  multica issue get <issue-id>
  ```

- [ ] **Step 4:** Manually change status (if you want to cancel)
  ```bash
  multica issue status <issue-id> --status cancelled
  ```

**Cleanup:** Your test issues will remain in the workspace. You can leave them as learning artifacts or cancel them.