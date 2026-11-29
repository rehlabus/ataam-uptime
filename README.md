# ataam-uptime

External uptime monitor for Ataam (API, dashboard and website, staging + production). Runs every 5 minutes on GitHub Actions; opens one issue on failure and closes it on recovery.

It also checks the HTTPS certificate of 7 hosts (ataam.net, www, app, api, www-staging, staging, api-staging) and fails as `cert-<host>` when fewer than 21 days are left or no certificate answers.

The workflow file holds no secrets. Settings → Secrets and variables → Actions:
- variable `UPTIME_MONITOR_ENABLED` = `true`
- variable `UPTIME_ALERT_TO` and secrets `UPTIME_SMTP_*` for e-mail alerts (optional)
