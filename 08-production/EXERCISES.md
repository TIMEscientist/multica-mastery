# Module 08 Exercises: Production Operations

## Exercise 8.1: Set Up Systemd Service

**Goal:** Run Multica daemon as a proper system service.

- [ ] **Step 1:** Stop any running manual daemon
  ```bash
  multica daemon start --help  # check if daemon is running
  # If running manually, stop it first
  ```

- [ ] **Step 2:** Create the env file
  ```bash
  cat > ~/.multica/env << 'EOF'
  PATH=/home/<you>/.local/bin:/usr/local/bin:/usr/bin:/bin
  MULTICA_CLAUDE_PATH=/usr/bin/claude
  MULTICA_CLAUDE_MODEL=claude-opus-4-6
  MULTICA_DAEMON_POLL_INTERVAL=3s
  MULTICA_DAEMON_HEARTBEAT_INTERVAL=15s
  EOF
  chmod 600 ~/.multica/env
  ```

- [ ] **Step 3:** Create the systemd service file
  ```bash
  sudo tee /etc/systemd/system/multica-daemon.service << 'EOF'
  [Unit]
  Description=Multica Agent Daemon
  After=network-online.target
  Wants=network-online.target

  [Service]
  Type=simple
  User=<you>
  ExecStart=/usr/local/bin/multica daemon start --foreground
  Restart=always
  RestartSec=5
  Environment=HOME=/home/<you>
  EnvironmentFile=/home/<you>/.multica/env

  [Install]
  WantedBy=multi-user.target
  EOF
  ```

- [ ] **Step 4:** Enable and start
  ```bash
  sudo systemctl daemon-reload
  sudo systemctl enable multica-daemon
  sudo systemctl start multica-daemon
  ```

- [ ] **Step 5:** Verify
  ```bash
  systemctl status multica-daemon
  multica runtime list
  ```
  Expected: service `active (running)`, runtimes `online`

## Exercise 8.2: Test Auto-Restart

**Goal:** Verify systemd restarts the daemon on crash.

- [ ] **Step 1:** Find the daemon PID
  ```bash
  systemctl status multica-daemon | grep "Main PID"
  ```

- [ ] **Step 2:** Kill the process
  ```bash
  sudo kill -9 <PID>
  ```

- [ ] **Step 3:** Wait 5 seconds and check
  ```bash
  sleep 5
  systemctl status multica-daemon
  ```
  Expected: service restarted with a new PID (Restart counter incremented)

## Exercise 8.3: Health Check Script

**Goal:** Create a watchdog that monitors the daemon.

- [ ] **Step 1:** Create the watchdog script
  ```bash
  cat > /home/<you>/multica-watchdog.sh << 'SCRIPT'
  #!/usr/bin/env bash
  # Multica daemon health check
  # Returns: 0=healthy, 1=unhealthy (caller handles remediation)
  set -euo pipefail

  FAILURES=0

  # 1. Daemon process alive
  if systemctl is-active --quiet multica-daemon 2>/dev/null; then
    echo "OK: daemon process alive"
  else
    echo "WARN: daemon process NOT running"
    FAILURES=$((FAILURES+1))
  fi

  # 2. Daemon connected to cloud
  status_output=$(multica daemon status 2>&1) || true
  if echo "$status_output" | grep -qi "running\|online"; then
    echo "OK: daemon connected to cloud"
  else
    echo "WARN: daemon not connected"
    FAILURES=$((FAILURES+1))
  fi

  # 3. Agent count (adjust expected count to your setup)
  agent_count=$(multica agent list 2>/dev/null | grep -c "Claude\|Hermes" || echo "0")
  if [ "$agent_count" -ge 1 ]; then
    echo "OK: $agent_count agents registered"
  else
    echo "WARN: no agents registered"
    FAILURES=$((FAILURES+1))
  fi

  if [ "$FAILURES" -gt 0 ]; then
    echo "FAIL: $FAILURES check(s) failed"
    exit 1
  fi

  echo "OK: all checks passed"
  exit 0
  SCRIPT
  chmod +x /home/<you>/multica-watchdog.sh
  ```

- [ ] **Step 2:** Test the watchdog
  ```bash
  /home/<you>/multica-watchdog.sh
  echo "Exit: $?"
  ```
  Expected: "OK: all checks passed", exit 0

- [ ] **Step 3:** Test failure detection
  ```bash
  sudo systemctl stop multica-daemon
  /home/<you>/multica-watchdog.sh
  echo "Exit: $?"
  ```
  Expected: "FAIL: ... check(s) failed", exit 1

- [ ] **Step 4:** Restart the daemon
  ```bash
  sudo systemctl start multica-daemon
  ```

## Exercise 8.4: Auto-Remediate

**Goal:** Automatically restart the daemon on failure.

- [ ] **Step 1:** Create remediation script
  ```bash
  cat > /home/<you>/multica-remediate.sh << 'SCRIPT'
  #!/usr/bin/env bash
  # Auto-remediate: restart multica daemon on health check failure
  set -euo pipefail

  MAX_ATTEMPTS=3
  ATTEMPT=0

  while [ "$ATTEMPT" -lt "$MAX_ATTEMPTS" ]; do
    ATTEMPT=$((ATTEMPT+1))
    echo "Remediation attempt $ATTEMPT/$MAX_ATTEMPTS: restarting multica-daemon"
    sudo systemctl restart multica-daemon
    sleep 5
    if systemctl is-active --quiet multica-daemon; then
      echo "OK: daemon restarted successfully on attempt $ATTEMPT"
      exit 0
    fi
  done

  echo "FAIL: daemon not recovered after $MAX_ATTEMPTS attempts"
  # Add alert logic here (email, Slack, etc.)
  exit 1
  SCRIPT
  chmod +x /home/<you>/multica-remediate.sh
  ```

- [ ] **Step 2:** Test the full loop
  ```bash
  sudo systemctl stop multica-daemon
  /home/<you>/multica-watchdog.sh || /home/<you>/multica-remediate.sh
  ```
  Expected: watchdog detects failure, remediate restarts daemon

- [ ] **Step 3:** Set up cron (optional)
  ```bash
  # Add to crontab for automatic monitoring every 5 minutes
  crontab -e
  # Add this line:
  # */5 * * * * /home/<you>/multica-watchdog.sh || /home/<you>/multica-remediate.sh
  ```

**Cleanup:** Your production setup is now complete. The daemon auto-starts on boot and is monitored.