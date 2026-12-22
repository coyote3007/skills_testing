---
name: backend-builder
description: Build and review server-side services. Covers architecture, data access, configuration, error handling, security basics, and deployment readiness.
version: 1.0.0
tags:
  - backend
  - server
  - services
---

# Backend Builder

Generic guidance for building reliable server-side services.

## When to use
- Designing a new service or module.
- Adding endpoints, jobs, or background workers.
- Reviewing data models, migrations, or query code.
- Hardening configuration and error handling.

## Workflow
1. Define boundaries: what this service owns, what it delegates.
2. Model the data first; migrations are code, review them like code.
3. Implement handlers with explicit input validation and typed errors.
4. Add logging and metrics at the boundaries (requests in, errors out).
5. Ship with health checks, graceful shutdown, and a runbook.

## Conventions
- Configuration comes from the environment; no secrets in the repo.
- Fail fast on startup for missing config; fail soft at runtime with retries.
- Idempotent handlers wherever possible; every side effect is retry-safe.
- Timeouts and limits on every outbound call.
- Migrations are reversible or have a documented forward-only plan.

## Pitfalls
- N+1 queries hidden inside loops.
- Unbounded memory growth from loading whole datasets.
- Swallowing exceptions without logging.
- Business logic inside HTTP handlers instead of a service layer.

## Verification
- Integration tests hit a real database, not mocks, for data paths.
- Load-test the hot path once before shipping.
- Verify error paths: invalid input, dependency down, timeout.