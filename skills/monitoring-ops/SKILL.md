---
name: monitoring-ops
description: Add observability to services and build alerting. Covers structured logging, metrics, tracing, SLOs, dashboards, and on-call readiness.
version: 1.0.0
tags:
  - monitoring
  - observability
  - sre
---

# Monitoring Ops

Generic guidance for making services observable and alertable.

## When to use
- Instrumenting a new or existing service.
- Designing alerts and dashboards.
- Reviewing incident response or postmortem readiness.

## Workflow
1. Define what "healthy" means first: SLOs for the user-facing paths.
2. Emit structured logs with correlation IDs at every request boundary.
3. Track the four golden signals: latency, traffic, errors, saturation.
4. Add traces for multi-service request paths.
5. Alert on symptoms (user impact), not causes (CPU high but user fine).

## Conventions
- Logs are structured JSON with consistent field names.
- Metrics use stable names with label cardinality under control.
- Every alert has a runbook link and an owner.
- Dashboards answer questions, not decorate walls.
- Health endpoints distinguish liveness from readiness.

## Pitfalls
- Unbounded label cardinality exploding the metrics backend.
- Logging sensitive data (tokens, PII) at info level.
- Alerts without actionability that train people to ignore them.
- Monitoring the infrastructure but not the user journey.

## Verification
- Kill a dependency in staging and confirm the right alert fires.
- Dashboards load in under a few seconds with real retention ranges.
- One full incident walkthrough: detect, page, diagnose, mitigate.