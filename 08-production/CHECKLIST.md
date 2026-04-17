# Module 08 Checklist

## Systemd Service
- [ ] I created the systemd service file
- [ ] I created the env file with correct PATH and permissions (chmod 600)
- [ ] I enabled the service with `systemctl enable`
- [ ] The daemon starts automatically on boot
- [ ] `systemctl status multica-daemon` shows active (running)

## Auto-Restart
- [ ] I killed the daemon process and systemd restarted it
- [ ] Restart counter incremented in systemctl status

## Health Checks
- [ ] I created a watchdog script that checks daemon health
- [ ] The watchdog returns exit 0 on healthy, exit 1 on unhealthy
- [ ] The watchdog detects when the daemon is stopped

## Auto-Remediation
- [ ] I created a remediation script that restarts the daemon
- [ ] The remediation has a max attempts limit (3)
- [ ] The full watchdog → remediate loop works
- [ ] I set up cron for automatic monitoring (optional)

## Troubleshooting
- [ ] I know how to check daemon logs with journalctl
- [ ] I know how to check runtime status with `multica runtime list`
- [ ] I know how to test connectivity with `multica runtime ping`
- [ ] I understand the double-remediation pitfall

## Complete when all boxes are checked ✓