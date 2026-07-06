# ADR-0005: BYOK, local-first, zero telemetry

**Status:** Accepted · **Date:** 2026-07-06

## Context

Specular reads users' proprietary source code and design assets. Trust is a prerequisite for adoption, and "sends your codebase to a SaaS" is a common objection to AI dev tools.

## Decision

- **BYOK only:** users supply their own API keys (Anthropic/OpenAI/Gemini) or run locally via Ollama. No Specular-operated backend, proxy, or key escrow.
- **Local-first:** scanning, validation, rendering, diffing all run on the user's machine. Only the configured provider receives data, limited to: target image, component-map *slice* (signatures, not source bodies), candidate code, diff feedback.
- **Zero telemetry:** no analytics or crash reporting. Any future change is opt-in and a major-version event.
- Keys come from env vars / local config; never written to artifacts, logs, or the map.

## Consequences

- No usage data to guide product decisions — compensated by the public eval benchmark and community feedback.
- No revenue path via hosting in-scope — acceptable; out of scope by design.
- These promises are enforceable review criteria (see SECURITY.md) and marketing-grade differentiators.
