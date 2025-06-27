# Monitoring

## Uptime Checks

Periodically check website uptime (HTTP or ping) every 5 minutes.

- **Task**: `check_website_uptime`
- **Parameters**:
  - `website_id`: UUID of the website.
  - `url`: Website URL.
- **Behavior**:
  - HTTP: Checks if status code is 200.
  - Ping: Checks if ICMP ping succeeds.
  - Logs results to `UptimeLog` (TimescaleDB Hypertable soon) with `check_type` for analytics.
  - Retries transient failures with full jitter (0–240s for 3 retries).
- **Metrics**:
  - Monitored via Prometheus/Grafana (task success, retry rates, latency).- PLANNED