# Cron Trigger Patterns

## Common Patterns

| Pattern | Meaning | Use Case |
|---------|---------|----------|
| `0 9 * * *` | Daily at 9:00 AM | Daily standup check |
| `0 9 * * 1-5` | Weekdays at 9:00 AM | Workday automation |
| `*/30 * * * *` | Every 30 minutes | Frequent monitoring |
| `0 */6 * * *` | Every 6 hours | Periodic health checks |
| `0 0 1 * *` | 1st of month at midnight | Monthly reports |
| `0 2 * * 0` | Sunday at 2:00 AM | Weekly cleanup |
| `0 0 * * *` | Daily at midnight | Nightly builds |

## Tips

- Cron runs on Multica Cloud (UTC timezone)
- `0 9 * * *` = 9:00 AM UTC. Adjust for your timezone.
- For UTC+7 (WIB): `0 2 * * *` = 9:00 AM WIB
- Avoid `* * * * *` (every minute) — it creates issues faster than agents can process them