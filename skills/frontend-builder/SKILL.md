---
name: frontend-builder
description: Build, review, and refactor frontend web UIs with modern frameworks. Covers component structure, state, styling, accessibility, and performance.
version: 1.0.0
tags:
  - frontend
  - web
  - ui
---

# Frontend Builder

Generic guidance for building production-quality frontend interfaces.

## When to use
- Scaffolding a new frontend feature or page.
- Reviewing or refactoring component code.
- Fixing layout, styling, or responsiveness issues.
- Improving accessibility or Core Web Vitals.

## Workflow
1. Understand the target: browser support, design system, existing stack.
2. Build components bottom-up: primitives first, then composition.
3. Keep state local; lift only when shared. Prefer derived state over duplicated state.
4. Style with the project's convention (CSS modules, Tailwind, CSS-in-JS). Never mix two systems in one feature.
5. Verify in a real browser before declaring done.

## Conventions
- One component per file, named after the component.
- Props are typed; avoid untyped escape hatches.
- No inline magic numbers; use design tokens.
- Accessibility is not optional: semantic HTML, labels, focus management, keyboard paths.
- Images need explicit width and height to avoid layout shift.

## Pitfalls
- Re-render loops from unstable dependencies in effects.
- Unbounded lists without virtualization.
- Client-side fetching where caching or SSR would be simpler.
- Hardcoded strings that should be i18n keys.

## Verification
- Lint and typecheck pass with zero new warnings.
- Unit tests cover component logic and edge cases.
- Manual check in browser: desktop and mobile widths, keyboard-only navigation.