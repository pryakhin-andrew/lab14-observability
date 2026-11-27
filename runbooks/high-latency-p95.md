# Runbook: HighLatencyP95

**Alert:** `job:http_request_duration_seconds:p95_1m > 0.5` for 1m, severity `ticket` (handle in working hours).

## What it means

5 % of requests take longer than 0.5 s over the last minute.

## What to check

1. Which route is slow: dashboard panel "p95 by route".
   ```promql
   histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
   ```
2. The slow requests in the logs:
   ```logql
   {service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"
   ```
3. Is the error rate up too? Then follow [high-error-rate.md](high-error-rate.md).

## How to fix

Roll back a slow release, fix the slow dependency, or (practice only) `curl -s -X POST "localhost:8000/chaos?slow_ms=0"`.

## Escalate to

A ticket for the lab14-app team. If p95 keeps growing and errors appear, page the on-call developer.
