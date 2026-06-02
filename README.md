# claude-otel-monitoring

Docker Compose stack for monitoring Claude Code usage via OpenTelemetry.

## Architecture

```mermaid
flowchart LR
    CC["Claude Code CLI"] -->|"OTLP gRPC :4317"| OC["OTel Collector"]
    OC -->|metrics| P["Prometheus\n:9090"]
    OC -->|logs| L["Loki\n:3100"]
    P --> G["Grafana\n:3000"]
    L --> G
```

## Quick Start

```bash
docker compose up -d
```

Grafana: http://localhost:3000 (admin/admin)

---

## Enabling OTel in Claude Code

Official docs: https://docs.claude.ai/en/docs/claude-code/monitoring-usage

### Required environment variables

```bash
# Enable telemetry
export CLAUDE_CODE_ENABLE_TELEMETRY=1

# Exporters
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp

# OTLP endpoint (point to your collector)
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://<collector-host>:4317

# Prometheus expects cumulative metrics
export OTEL_METRICS_TEMPORALITY_PREFERENCE=cumulative
```

### Recommended additions

```bash
# Include tool details and file paths in logs
export OTEL_LOG_TOOL_DETAILS=1

# Tag telemetry with your project/team
export OTEL_RESOURCE_ATTRIBUTES="project=my-project,team=platform"

# Tune export intervals (ms)
export OTEL_METRIC_EXPORT_INTERVAL=60000
export OTEL_LOGS_EXPORT_INTERVAL=5000
```

### Persist via shell profile

Add the above exports to `~/.zshrc` or `~/.bashrc` so every Claude Code session picks them up automatically.

### Verify data is flowing

```bash
# Check collector received data
docker logs otel-collector --tail 20

# Query Prometheus
curl 'http://localhost:9090/api/v1/query?query=claude_code_token_usage_tokens_total'

# Query Loki
curl 'http://localhost:3100/loki/api/v1/query?query={service_name="claude-code"}'
```

---

## Stack Operations

Run on the monitoring host (`/opt/docker/claude-otel-monitoring`):

```bash
git pull

# Restart services
docker compose up -d --force-recreate prometheus loki
docker compose up -d

# Logs
docker logs otel-collector --tail 50
docker logs prometheus --tail 50
docker logs loki --tail 50
```

## Dashboards

| Dashboard | UID | Source |
|-----------|-----|--------|
| Claude Code Usage Dashboard | `claude-code-usage` | Auto-provisioned from `grafana/provisioning/dashboards/json/claude-usage.json` |
| Claude Code Usage Dashboard 2 | `claude-code-usage-2` | Managed via Grafana MCP; local copy at `grafana/claude-usage-dashboard.json` |

After every MCP push to `claude-code-usage-2`, sync the local copy:
1. Fetch via `mcp__grafana__get_dashboard_by_uid` (UID: `claude-code-usage-2`)
2. Overwrite `grafana/claude-usage-dashboard.json`
