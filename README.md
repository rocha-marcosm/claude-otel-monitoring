# claude-otel-monitoring

Docker Compose stack for monitoring Claude Code usage via OpenTelemetry.

## Architecture

```mermaid
flowchart LR
    CC["Claude Code CLI"] -->|"OTLP gRPC :4317"| A["Grafana Alloy"]
    A -->|metrics| P["Prometheus\n:9090"]
    A -->|logs| L["Loki\n:3100"]
    A -->|traces| T["Tempo\n:4317"]
    P --> G["Grafana\n:3000"]
    L --> G
    T --> G
```

## Quick Start

```bash
docker compose up -d
```

Grafana: http://localhost:3000 (admin/admin)

---

## Enabling OTel in Claude Code

Official docs: https://code.claude.com/docs/en/monitoring-usage

### Configuration via `~/.claude/settings.json`

Add the `env` block to your global Claude Code settings to enable telemetry for all sessions:

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://<host>:4317",
    "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE": "cumulative",
    "OTEL_LOG_USER_PROMPTS": "1",
    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_RESOURCE_ATTRIBUTES": "service.name=claude-code,project=default",
    "OTEL_TRACES_EXPORT_INTERVAL": "1000"
  }
}
```

### Per-project tagging with `project`

`OTEL_RESOURCE_ATTRIBUTES` includes a `project` tag used by the Grafana dashboard to filter and group metrics/logs by project. The global settings set it to `default`.

Override it per project by adding `.claude/settings.local.json` to each project folder:

```json
{
  "env": {
    "OTEL_RESOURCE_ATTRIBUTES": "service.name=claude-code,project=my-project-name"
  }
}
```

Claude Code merges settings from global → project → local, so this override applies only within that directory. `.claude/settings.local.json` is gitignored by default — safe for personal config without committing to the repo.

---

## Stack Operations

Run on the monitoring host (`/opt/docker/claude-otel-monitoring`):

```bash
git pull

# Restart services
docker compose up -d --force-recreate prometheus loki
docker compose up -d

# Logs
docker logs alloy --tail 50
docker logs prometheus --tail 50
docker logs loki --tail 50
```

### Verify data is flowing

```bash
# Check Alloy received data
docker logs alloy --tail 20

# Query Prometheus
curl 'http://localhost:9090/api/v1/query?query=claude_code_token_usage_tokens_total'

# Query Loki
curl 'http://localhost:3100/loki/api/v1/query?query={service_name="claude-code"}'
```

## Dashboard

| Dashboard | UID | Source |
|-----------|-----|--------|
| Claude Code Usage Dashboard | `claude-code-usage` | Auto-provisioned from `grafana/provisioning/dashboards/json/claude-usage.json` |
