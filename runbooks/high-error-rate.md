# Runbook: HighErrorRate

**Alert:** `job:http_errors:ratio_rate1m > 0.02 and job:http_requests:rate1m > 0.5` for 1m, severity `page`.

## What it means

More than 2 % of requests to lab14-app ended with a 5xx status over the last minute, while the app
gets real traffic (more than 0.5 requests/s).

## Impact

Users see errors. On `/api/orders` that means orders are not shown. Every minute of this burns the error budget.

## What to check, in this order

1. Is it all routes or one? Grafana, dashboard "lab14 — RED", panels "Errors — 5xx ratio" and "Rate".
   ```promql
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
2. Did something change? A deploy, a config change, a chaos switch:
   ```bash
   docker compose ps lab14-app
   curl -s localhost:8000/version
   ```
3. What do the failing requests say? Grafana → Explore → Loki:
   ```logql
   {service="lab14-app"} | json | status >= 500
   sum by (msg) (count_over_time({service="lab14-app"} | json | level="ERROR" [5m]))
   ```
4. Follow one failing request by its `request_id`:
   ```logql
   {service="lab14-app"} |= "<request_id>"
   ```
5. Is latency up too? A slow dependency often shows as timeouts first: panel "Duration — p50 / p95".

## How to fix

- A bad release or config: roll back to the previous image or config, `docker compose up -d lab14-app`.
- The fault switch (practice only): `curl -s -X POST "localhost:8000/chaos?error_rate=0"`.
- A dependency is down (`database timeout` in the logs): fix or fail over the dependency, the app recovers by itself.
- Confirm: the 5xx ratio goes back to 0 and Alertmanager sends `[RESOLVED] HighErrorRate`.

## Escalate to

The on-call developer of lab14-app. If the cause is the database or the network, the platform on-call.
