# Module 05 Exercises: Projects & Organization

## Exercise 5.1: Create a Project

**Goal:** Organize issues into a project.

- [ ] **Step 1:** Create a project
  ```bash
  multica project create --title "Website Redesign"
  ```
  Note the project ID from the response.

- [ ] **Step 2:** Verify
  ```bash
  multica project list
  ```

## Exercise 5.2: Add Issues with Priorities

**Goal:** Create prioritized issues in a project.

- [ ] **Step 1:** Create issues with different priorities
  ```bash
  # Urgent: production bug
  multica issue create \
    --title "Fix payment processing crash" \
    --description "Users cannot complete checkout. Investigate the payment module error." \
    --priority urgent \
    --project <PROJECT_ID> \
    --assignee "Architect"

  # High: important feature
  multica issue create \
    --title "Add user authentication" \
    --description "Implement JWT-based auth for the API." \
    --priority high \
    --project <PROJECT_ID> \
    --assignee "Auto-Coder"

  # Medium: nice to have
  multica issue create \
    --title "Add loading spinner" \
    --description "Add a loading spinner component to the dashboard." \
    --priority medium \
    --project <PROJECT_ID> \
    --assignee "Hermes-Impl-1"

  # Low: cleanup
  multica issue create \
    --title "Refactor CSS class names" \
    --description "Rename CSS classes to follow BEM convention." \
    --priority low \
    --project <PROJECT_ID>

  # None: backlog item
  multica issue create \
    --title "Research GraphQL migration" \
    --description "Evaluate whether migrating from REST to GraphQL makes sense." \
    --priority none \
    --project <PROJECT_ID>
  ```

- [ ] **Step 2:** Add a due date to the urgent issue
  ```bash
  multica issue update <urgent-issue-id> --due-date "2026-04-20T00:00:00Z"
  ```

- [ ] **Step 3:** Search for issues
  ```bash
  multica issue search "payment"
  ```

- [ ] **Step 4:** View the project on the board UI
  Visit https://app.multica.ai — navigate to your project

**Cleanup:** You can delete test projects with `multica project delete <id>`, or keep them as reference.