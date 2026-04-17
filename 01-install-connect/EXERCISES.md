# Module 01 Exercises: Install & Connect

## Exercise 1.1: Install the Multica CLI

**Goal:** Install `multica` and verify it works.

- [ ] **Step 1:** Download and install
  ```bash
  curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash
  ```

- [ ] **Step 2:** Verify installation
  ```bash
  multica --version
  ```
  Expected: version number printed (e.g., `0.2.5`)

- [ ] **Step 3:** Check binary location
  ```bash
  which multica
  ```
  Expected: `/home/<you>/.local/bin/multica` or `/usr/local/bin/multica`

---

## Exercise 1.2: Authenticate with Multica Cloud

**Goal:** Connect your CLI to your Multica Cloud account.

- [ ] **Step 1:** Choose your auth method

  **If you have a browser:**
  ```bash
  multica setup
  ```
  A browser opens for OAuth. Authorize and return to terminal.

  **If you're on a headless server:**
  1. Visit https://multica.ai/login from your local browser
  2. Generate a personal access token
  3. Run:
  ```bash
  multica login --token <your-token>
  ```

- [ ] **Step 2:** Verify authentication
  ```bash
  multica config show
  ```
  Expected: shows `server_url`, `app_url`, and `workspace_id`

---

## Exercise 1.3: Start the Daemon and Verify Runtimes

**Goal:** Daemon running with all your agent CLIs detected.

- [ ] **Step 1:** Start the daemon
  ```bash
  multica daemon start
  ```

- [ ] **Step 2:** Wait 5 seconds, then check runtimes
  ```bash
  multica runtime list
  ```
  Expected: at least one runtime shows `online` (e.g., `Claude (your-machine)` or `Hermes (your-machine)`)

- [ ] **Step 3:** Check daemon status
  ```bash
  multica daemon status
  ```
  Expected: `Daemon: running` with PID and uptime

- [ ] **Step 4:** If Hermes is missing from runtime list, fix PATH

  Check if hermes is installed:
  ```bash
  which hermes
  ```
  If it's in `~/.local/bin/hermes`, add PATH to the env file:
  ```bash
  echo 'PATH=/home/<you>/.local/bin:/usr/local/bin:/usr/bin:/bin' >> ~/.multica/env
  ```
  Then restart the daemon:
  ```bash
  multica daemon start  # or: sudo systemctl restart multica-daemon
  ```

  Verify again: `multica runtime list`

---

## Exercise 1.4: Verify End-to-End

**Goal:** Confirm everything works by viewing your workspace.

- [ ] **Step 1:** Visit https://app.multica.ai — you should see your workspace
- [ ] **Step 2:** Your runtimes should appear as "online" on the board
- [ ] **Step 3:** Run `multica agent list` — default agents may already be visible

**Cleanup:** None needed — your daemon keeps running.