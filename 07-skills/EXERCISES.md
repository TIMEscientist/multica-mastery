# Module 07 Exercises: Skills

## Exercise 7.1: Create a Code Review Skill

**Goal:** Create a reusable skill and assign it to an agent.

- [ ] **Step 1:** Create the skill
  ```bash
  multica skill create \
    --name "code-review-checklist" \
    --description "Security and quality checklist for code reviews" \
    --content "## Code Review Checklist

Before approving any code change, verify:

### Security
- No SQL injection or XSS vulnerabilities
- No hardcoded secrets
- Proper auth checks on all endpoints

### Quality
- Code follows project conventions
- Functions are concise (<30 lines)
- Error handling covers edge cases

### Testing
- New functionality has tests
- Edge cases covered
- No skipped tests without justification"
  ```

- [ ] **Step 2:** Verify the skill
  ```bash
  multica skill list
  ```
  Expected: "code-review-checklist" appears in the list

- [ ] **Step 3:** Get skill details
  ```bash
  multica skill get code-review-checklist
  ```
  Expected: Shows the full content you created in Step 1

## Exercise 7.2: Assign Skill to Agent

**Goal:** Make an agent use the skill.

- [ ] **Step 1:** Assign the skill to your Architect agent
  ```bash
  multica agent skills Architect
  ```
  Follow the prompts to assign the code-review-checklist skill.

- [ ] **Step 2:** Test — assign a code review task
  ```bash
  multica issue create \
    --title "Review API code" \
    --description "Review the code in /tmp/autocoder_test.py for security and quality issues." \
    --assignee "Architect"
  ```

- [ ] **Step 3:** Observe — the agent should follow the checklist from the skill when reviewing the code. Check the agent's output for references to security, quality, and testing categories.

## Exercise 7.3: Import a Skill

**Goal:** Import an external skill.

- [ ] **Step 1:** Import from skills.sh
  ```bash
  multica skill import --url https://skills.sh/git-commit-conventions
  ```

- [ ] **Step 2:** Verify the imported skill
  ```bash
  multica skill list
  ```
  Expected: "git-commit-conventions" appears alongside your other skills

- [ ] **Step 3:** Inspect the imported content
  ```bash
  multica skill get git-commit-conventions
  ```

**Cleanup:** Delete test skills when finished:
```bash
multica skill delete code-review-checklist
multica skill delete git-commit-conventions
```
