# Module 06 Exercises: Autopilots

## Exercise 6.1: Create a Daily Autopilot

**Goal:** Set up a daily automated task.

- [ ] **Step 1:** Create the autopilot
  ```bash
  multica autopilot create \
    --title "Daily Standup Check" \
    --mode create_issue \
    --agent "Auto-Coder" \
    --description "Check the status of all open issues in the workspace. Summarize: how many are todo, in_progress, and done. Flag any issues that have been in_progress for more than 24 hours." \
    --priority medium
  ```
  Note the autopilot ID from the response.

- [ ] **Step 2:** Add a schedule trigger (every day at 9 AM)
  ```bash
  multica autopilot trigger-add <autopilot-id> --schedule "0 9 * * *"
  ```

- [ ] **Step 3:** Verify the autopilot
  ```bash
  multica autopilot get <autopilot-id>
  ```

## Exercise 6.2: Manual Trigger and Check Results

**Goal:** Test an autopilot without waiting for the schedule.

- [ ] **Step 1:** Manually trigger the autopilot
  ```bash
  multica autopilot trigger <autopilot-id>
  ```

- [ ] **Step 2:** Check the created issue
  ```bash
  multica issue list
  ```
  Expected: a new issue with title matching the autopilot's issue-title-template or description

- [ ] **Step 3:** View execution history
  ```bash
  multica autopilot runs <autopilot-id>
  ```

- [ ] **Step 4:** List all autopilots
  ```bash
  multica autopilot list
  ```

**Cleanup:** Delete test autopilots with `multica autopilot delete <id>`