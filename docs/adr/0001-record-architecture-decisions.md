# ADR-0001: Record architecture decisions

**Status:** Accepted · **Date:** 2026-07-06

## Context

Specular makes several non-obvious technical bets (static scanning, AST validation, SSIM loop). Contributors need the *why*, not just the *what*, or the same debates repeat.

## Decision

Record architecturally significant decisions as numbered ADRs in `docs/adr/`, using this format (Status/Context/Decision/Consequences). ADRs are immutable once accepted; reversals get a new ADR that supersedes the old one.

## Consequences

Slight process overhead on big decisions; in exchange, PR reviews can point at an ADR instead of relitigating, and new contributors get the reasoning trail.
