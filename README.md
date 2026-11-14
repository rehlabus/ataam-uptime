# ataam-uptime

External uptime monitor for Ataam (API, dashboard and website, staging + production). Runs every 5 minutes on GitHub Actions; opens one issue on failure and closes it on recovery.

The workflow file holds no secrets. Settings → Secrets and variables → Actions:
- variable `UPTIME_MONITOR_ENABLED` = `true`
- variable `UPTIME_ALERT_TO` and secrets `UPTIME_SMTP_*` for e-mail alerts (optional)
