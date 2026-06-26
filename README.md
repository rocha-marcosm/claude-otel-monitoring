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

## Enabling OTel in OpenCode

OpenCode's native `experimental.openTelemetry` flag only generates AI-SDK spans and ships **no exporter**, so nothing reaches the collector. Instead this stack ingests OpenCode telemetry via the [`@devtheops/opencode-plugin-otel`](https://www.npmjs.com/package/@devtheops/opencode-plugin-otel) plugin, which mirrors Claude Code's monitoring signals (metrics + logs + traces) over OTLP.

### 1. Install the plugin

Add it to your OpenCode config at `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@devtheops/opencode-plugin-otel"]
}
```

The plugin auto-installs its OpenTelemetry SDK dependencies on first launch — no manual `bun install` required.

### 2. Configure via environment variables

Set these in your shell profile (`~/.zshrc`, `~/.bashrc`). The plugin is **opt-in** — it stays inert until `OPENCODE_ENABLE_TELEMETRY` is set.

```bash
export OPENCODE_ENABLE_TELEMETRY=1
export OPENCODE_OTLP_ENDPOINT=http://<host>:4317   # Alloy OTLP gRPC entrypoint — full URL w/ scheme required
export OPENCODE_OTLP_PROTOCOL=grpc                  # grpc | http/protobuf | http/json

# Per-project tagging — becomes the `project` label/stream-label, used by the dashboard's $project variable.
# Merged into the OTel resource (copied to OTEL_RESOURCE_ATTRIBUTES by the plugin).
export OPENCODE_RESOURCE_ATTRIBUTES="project=$(basename "$PWD")"
```

> The plugin hard-codes `service.name=opencode`, so Alloy promotes `service_name="opencode"` to a Loki stream label / Prometheus label automatically — no need to set it yourself. We intentionally keep the **default `opencode.` metric prefix** (do NOT set `OPENCODE_METRIC_PREFIX`); the OpenCode dashboard queries `opencode_*` metrics and `service_name="opencode"`.

### Per-project tagging with `project`

Like the Claude Code setup, the `project` resource attribute is used by the Grafana dashboard to filter and group by project. Set it per project (e.g. via [direnv](https://direnv.net/) `.envrc`, or a project-scoped shell) so each repo reports under its own name:

```bash
export OPENCODE_RESOURCE_ATTRIBUTES="project=my-project-name"
```

If unset, data still flows but lands with no `project` label (the dashboard's "All" selection still shows it).

### What gets collected

| Signal | Examples | Backend |
|--------|----------|---------|
| Metrics | `opencode_session_count_total`, `opencode_token_usage_tokens_total{type=…}`, `opencode_model_usage_total`, `opencode_lines_of_code_total`, `opencode_commit_count_total`, `opencode_tool_duration_milliseconds_*`, `opencode_retry_count_total`, `opencode_subtask_count_total` | Prometheus |
| Logs | `session.created`, `session.idle`, `api_request` (cost/tokens/duration), `api_error`, `tool_result`, `commit`, `user_prompt`, `subtask_invoked` | Loki |
| Traces | `opencode.session` (root run), `opencode.llm`, `opencode.tool.*` | Tempo |

Cost is emitted in **USD directly** (`api_request` log attribute `cost_usd`) — unlike Claude Code's `cost_usd_micros`. The `opencode:cost_usd:sum5m` Loki recording rule (`loki/rules/fake/opencode-cost.yaml`) backs the daily-cost panel.

> **Field-name caveat:** Prometheus metric names and Loki `attributes_*` fields are derived from the OTLP→Prometheus/Loki translation (unit suffixes, `attributes_` JSON nesting). They follow the same rendering as the working Claude Code pipeline, but verify against live data on first ingest (see "Verify data is flowing" below, substituting `service_name="opencode"`) and adjust dashboard queries if a unit suffix differs (e.g. histogram `_milliseconds_` naming).

### Other backends

The plugin also targets managed collectors directly (SigNoz, Datadog, Honeycomb, Grafana Cloud) via `OPENCODE_OTLP_HEADERS` / `OPENCODE_OTLP_PROTOCOL`. See the [plugin README](https://github.com/DEVtheOPS/opencode-plugin-otel#configuration).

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

| Dashboard | UID | Folder | Source |
|-----------|-----|--------|--------|
| Claude Code Usage Dashboard | `claude-code-usage` | Claude Code | Auto-provisioned from `grafana/provisioning/dashboards/json/claude-usage.json` |
| OpenCode Usage Dashboard | `opencode-usage` | OpenCode | Auto-provisioned from `grafana/provisioning/dashboards/json-opencode/opencode-usage.json` |
