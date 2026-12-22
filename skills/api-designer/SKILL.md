---
name: api-designer
description: Design and review HTTP APIs. Covers resource modeling, versioning, error contracts, pagination, authentication, and OpenAPI documentation.
version: 1.0.0
tags:
  - api
  - rest
  - integration
---

# API Designer

Generic guidance for designing consistent, evolvable HTTP APIs.

## When to use
- Designing new endpoints or a public API surface.
- Reviewing an existing API for consistency and breaking changes.
- Writing or validating OpenAPI specifications.

## Workflow
1. Model resources as nouns; operations as HTTP verbs.
2. Define the error contract before the happy path.
3. Version from day one; decide what counts as breaking.
4. Paginate every collection endpoint from the start.
5. Document with OpenAPI and generate clients where possible.

## Conventions
- Nouns for paths; verbs only for actions that cannot be a verb (`/orders/{id}/cancel`).
- Consistent error shape: `{ "error": { "code", "message", "details" } }`.
- Cursor pagination for large or mutable sets; offset only for small static ones.
- Idempotency keys on all mutating endpoints that clients may retry.
- Auth via standard schemes (Bearer/OAuth2); never in query strings.

## Pitfalls
- Leaking internal IDs or stack traces in error responses.
- Mixed case conventions across endpoints.
- Endpoints that return different shapes for success and empty states.
- Breaking changes hidden behind "minor" version bumps.

## Verification
- OpenAPI spec lints clean.
- Contract tests cover 4xx and 5xx paths, not just 200.
- One real consumer integrates against the documented contract.