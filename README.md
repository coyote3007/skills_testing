# Skill Marketplace

A sample repository of generic coding skills, used as test fixtures for skill
scouting and marketplace tooling.

## Structure

- `skills/<skill-id>/SKILL.md` - one skill per directory, Markdown with YAML
  frontmatter (name, description, version, tags).
- `registry/index.json` - machine-readable index with metadata and a SHA-256
  checksum of each skill entry point.

## Skills

| ID | Domain |
|----|--------|
| frontend-builder | Frontend web UIs |
| backend-builder | Server-side services |
| api-designer | HTTP API design |
| test-engineer | Testing and CI |
| monitoring-ops | Observability and alerting |

## Using the registry

Each entry in `registry/index.json` contains the skill id, description, tags,
the path to its entry point, and the SHA-256 of that file. Scanning tools can
verify integrity by recomputing the checksum and comparing it to the index.