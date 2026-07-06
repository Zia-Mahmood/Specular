# ADR-0003: `specular.map.json` is the central contract; imports validated by AST, not model self-reporting

**Status:** Accepted · **Date:** 2026-07-06

## Context

The core differentiator is codebase-aware generation. Two failure modes kill trust instantly: the model importing components that don't exist, and the model inventing prop APIs. LLM self-reporting ("I only used listed components") is unreliable by construction.

## Decision

1. The scanner emits a schema-versioned `specular.map.json` — components, canonical import paths (alias-aware), prop signatures, CVA variants, design tokens. Every other package consumes the map; nothing else grounds generation.
2. Validation is **deterministic post-processing**: generated code is parsed with ts-morph; every import specifier and used prop is checked against the map. Violations produce a structured repair prompt; after K failed repairs, the run fails loudly rather than emitting broken code.
3. The map is deterministic and stably ordered, so it can be committed and diffed like a lockfile.

## Consequences

- Scanner correctness becomes the project's highest-leverage investment (monorepos, barrel files, path aliases must work).
- Repair round-trips cost tokens/latency — bounded by K.
- A schema version field is mandatory from day one; downstream packages must tolerate additive changes.
