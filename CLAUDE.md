# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

`cowork-observability` houses two services in one repo: **Audit Service** and **Telemetry Service**. They share the ObservabilityAudit bounded context and are both Phase 3, but have very different storage and retention characteristics.

**Phase:** 3

## Architecture

```
audit/      ← Audit Service: immutable, append-only security event log
telemetry/  ← Telemetry Service: operational traces, metrics, system health
```

## Tech Stack

Python, FastAPI, Pydantic models from `cowork-platform`.

## Audit Service vs Telemetry Service

| Dimension | Audit | Telemetry |
|-----------|-------|-----------|
| Purpose | Security and compliance | Operational observability |
| Retention | Long-term (months to years) | Short-term (days to weeks) |
| Mutability | Immutable, append-only | Mutable (aggregated, rolled up) |
| Storage | DynamoDB | OpenTelemetry-compatible backend |
| Sensitivity | High (approval decisions, access records) | Low (no business content) |

## Shared Event Envelope

Both services accept the same envelope format:
```json
{
  "eventId": "...", "eventType": "...", "timestamp": "...",
  "tenantId": "...", "userId": "...", "workspaceId": "...",
  "sessionId": "...", "taskId": "...",
  "component": "...", "boundedContext": "...", "severity": "...",
  "payload": {}
}
```

## Audit Service

**Endpoint:** `POST /audit/events` → `202 Accepted`

**DynamoDB Table:** `{env}-audit-events`

| Key | Value |
|-----|-------|
| PK | `sessionId` (String) |
| SK | `timestamp#eventId` (String) |
| TTL | `ttl` (per tenant retention, default 1 year) |

| GSI | PK | SK | Use |
|-----|----|----|-----|
| `tenantId-index` | `tenantId` | `timestamp#eventId` | Cross-session compliance reporting |
| `eventId-index` | `eventId` | — | Direct lookup by event ID |

Append-only — no updates or deletes before TTL.

## Telemetry Service

**Endpoints:** `POST /telemetry/events` → `202 Accepted`, `POST /telemetry/traces` → `202 Accepted`

**No DynamoDB.** Routes to an OpenTelemetry-compatible backend (CloudWatch, Jaeger, Grafana Tempo, etc.). Local testing: stdout logging or LocalStack CloudWatch emulation.

Trace spans include `traceId`, `spanId`, `parentSpanId` for distributed trace correlation across components.

## Caller Contract

Both services are fire-and-forget with retry. Agent execution must **never** block on audit/telemetry confirmation. No business content (file contents, prompts, code) in payloads — metadata only.

Until Phase 3, callers should treat `POST /audit/events` and `POST /telemetry/events` as no-ops or log locally.

## Design Docs

- Audit: `cowork-infra/docs/services/audit-service.md`
- Telemetry: `cowork-infra/docs/services/telemetry-service.md`

---

## Engineering Standards

### Project Structure

Two FastAPI applications in one repo, with shared code:

```
cowork-observability/
  CLAUDE.md
  README.md
  Makefile
  pyproject.toml
  .python-version             # 3.12
  .env.example
  src/
    shared/                   # Shared code between audit and telemetry
      __init__.py
      event_envelope.py       # Event envelope validation (shared schema)
      middleware.py           # Shared FastAPI middleware
    audit_service/
      __init__.py
      main.py                 # FastAPI app factory
      config.py
      dependencies.py
      routes/
        __init__.py
        health.py
        events.py             # POST /audit/events
      services/
        __init__.py
        audit_service.py
      repositories/
        __init__.py
        base.py               # AuditRepository Protocol
        dynamo.py             # DynamoDB append-only repository
        memory.py             # InMemoryAuditRepository
      models/
      exceptions.py
    telemetry_service/
      __init__.py
      main.py                 # FastAPI app factory
      config.py
      dependencies.py
      routes/
        __init__.py
        health.py
        events.py             # POST /telemetry/events
        traces.py             # POST /telemetry/traces
      services/
        __init__.py
        telemetry_service.py
        otel_exporter.py      # OpenTelemetry export adapter
      models/
      exceptions.py
  tests/
    unit/
      audit/
      telemetry/
      shared/
    service/
      audit/                  # DynamoDB Local for audit repo
    fixtures/
    conftest.py
  Dockerfile.audit            # Separate Dockerfile per service
  Dockerfile.telemetry
```

### Python Tooling

Same as session-service: Python 3.12+, ruff, mypy --strict, pytest, 90% unit coverage.

### Two Services, Separate Deployments

Although they share a repo, audit and telemetry deploy as **separate ECS services** with separate Docker images. The Makefile has per-service targets:

```
make test-audit          # pytest tests/unit/audit/ tests/unit/shared/
make test-telemetry      # pytest tests/unit/telemetry/ tests/unit/shared/
make test                # All unit tests
make test-service        # DynamoDB Local tests (audit only)
make docker-build-audit  # Build audit Docker image
make docker-build-telemetry # Build telemetry Docker image
```

Plus the standard: `help`, `install`, `lint`, `format`, `format-check`, `typecheck`, `coverage`, `check`, `clean`.

### Audit Service Specifics

- **Append-only DynamoDB**: No updates or deletes. Composite sort key `timestamp#eventId` for time-range queries.
- **TTL**: Per-tenant retention policy (default 1 year). `ttl` attribute set on write.
- **High-throughput ingest**: Callers send fire-and-forget. The endpoint returns `202 Accepted` immediately after DynamoDB write succeeds.
- **Event validation**: Validate against the event envelope schema from `cowork-platform` before writing.

### Telemetry Service Specifics

- **No DynamoDB**: Routes events and traces to an OpenTelemetry-compatible backend.
- **`otel_exporter.py`**: Adapter that translates internal event/trace format to OTLP (OpenTelemetry Protocol).
- **Local development**: Events logged to stdout in JSON format. No external dependency needed.
- **Trace correlation**: Validate `traceId`, `spanId`, `parentSpanId` presence and format.

### Error Handling

Both services: return `202 Accepted` on success. On validation failure, return `400`. On internal error, return `500` but **never block the caller** — callers treat submission as fire-and-forget.

### Testing

- **Audit unit tests**: InMemory repo. Test event ingestion, validation, TTL calculation, query by sessionId, query by tenantId.
- **Audit service tests** (DynamoDB Local): Test DynamoDB repository — append, query, GSI queries, TTL attribute.
- **Telemetry unit tests**: Test event/trace validation, OTLP format translation, stdout logging fallback.
- **Shared tests**: Test event envelope validation against schema.

### Docker

Separate Dockerfiles (`Dockerfile.audit`, `Dockerfile.telemetry`). Both follow multi-stage pattern, non-root user, health check.
