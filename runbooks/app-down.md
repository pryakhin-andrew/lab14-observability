# Runbook: AppDown

**Alert:** `up{job="lab14-app"} == 0 or absent(up{job="lab14-app"})` for 30s, severity `page`.
While it fires, Alertmanager inhibits `HighErrorRate` and `HighLatencyP95`: they are symptoms of the same outage.

## What it means

Prometheus can't scrape lab14-app (`up == 0`), or there is no target at all (`absent`), for example
all containers or pods are gone.

## Impact

Full outage: every request to the app fails. Also no metrics, so the dashboard goes empty.

## What to check, in this order

1. Prometheus → Status → Target health: is `lab14-app` DOWN, and what is the scrape error?
   ```promql
   up{job="lab14-app"}
   ```
2. Is the container running? Did it restart or exit?
   ```bash
   docker compose ps lab14-app
   docker compose logs --tail 50 lab14-app
   ```
3. Does the app answer locally?
   ```bash
   curl -si localhost:8000/healthz
   ```
4. The last log lines before it stopped (a traceback, OOM, a startup error):
   ```logql
   {service="lab14-app"}
   {service="lab14-app"} | __error__!=""
   ```

## How to fix

- Stopped or crashed: `docker compose start lab14-app` (or `up -d`), then check the logs for the reason.
- Crash loop after a release: roll back to the previous image.
- Prometheus can't reach it but the app works: check the network and the scrape target in `monitoring/prometheus.yml`.
- Confirm: the target is UP again and Alertmanager sends `[RESOLVED] AppDown`.

## Escalate to

The on-call developer of lab14-app right away (severity `page`). If the host or Docker itself is broken, the platform on-call.
