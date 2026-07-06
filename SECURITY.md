# Security Policy

## Our promises

Specular is a **local-first** tool. These are hard guarantees, enforced in code review and CI:

1. **Your code never leaves your machine**, except the minimal context (component map slice + target image) sent to the LLM provider *you* configured. No Specular-operated backend exists.
2. **BYOK — keys stay local.** API keys are read from environment variables or your local config file, are never written to generated artifacts, logs, or the component map, and are never transmitted anywhere except directly to your chosen provider.
3. **Zero telemetry.** No analytics, no crash reporting, no "anonymous usage stats". If this ever changes it will be opt-in and a major-version event.
4. **Artifact trails are local.** Generation runs store inputs/iterations/diffs on disk for debuggability (`.specular/runs/`). This directory should be gitignored (the default scaffold does this) — treat it as potentially containing screenshots of proprietary UI.

## What gets sent to your LLM provider

Per generation request: the target image, a *slice* of `specular.map.json` (component names, prop signatures, token names — not source code bodies), the generated candidate code, and diff feedback. Review `specular.map.json` after scanning if your repo is sensitive; it is a plain JSON file.

## Supported versions

Pre-1.0: only the latest minor release receives security fixes.

## Reporting a vulnerability

Please **do not** open a public issue for security reports.

- Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories) on this repository, or
- Email the maintainers (see repository profile).

You can expect an acknowledgement within **72 hours** and a fix or mitigation plan within **14 days** for confirmed issues. Credit is given in release notes unless you prefer otherwise.

## Scope of concern for reviewers

Areas we treat as security-sensitive in PR review:

- Key handling in `packages/pipeline` provider adapters.
- The render harness (`packages/harness`) executes *generated* code — it must stay sandboxed (isolated Vite root, no filesystem/network access from rendered components beyond the dev server, headless browser context).
- The scanner parses arbitrary repos — parser crashes are bugs, but code execution during scan is a vulnerability (scanning must be purely static).
