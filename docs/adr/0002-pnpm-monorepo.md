# ADR-0002: pnpm workspaces monorepo

**Status:** Accepted · **Date:** 2026-07-06

## Context

Specular is five tightly-coupled packages (scanner, pipeline, harness, diff, cli) plus a web app and an eval suite. They share types (the map schema, feedback objects) and release together pre-1.0.

## Decision

Single repo, pnpm workspaces (`packages/*`, `apps/*`, `evals`). Versioning and publishing via changesets. The CLI (`specular`) is the primary published artifact; internal packages publish under the `@specular/*` scope so advanced users can consume e.g. the scanner alone.

## Consequences

- One `pnpm install`, one CI, atomic cross-package changes.
- Contributors need pnpm (mitigated by `corepack enable` + `packageManager` field).
- No independent repo lifecycles — acceptable pre-1.0; revisit if a package (likely `scanner`) grows an independent community.
