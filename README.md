# Specular

> Design-to-code that writes code the way **your** codebase does — real imports of your real components, verified by a visual diff loop.

[![CI](https://img.shields.io/badge/CI-pending-lightgrey)](.github/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Status: pre-alpha](https://img.shields.io/badge/status-pre--alpha-orange)](docs/PROGRESS.md)

**Status: pre-alpha.** This repository currently contains the project plan, architecture, and scaffolding. See [docs/PROGRESS.md](docs/PROGRESS.md) for what is implemented and [docs/ROADMAP.md](docs/ROADMAP.md) for what is next.

---

## What is Specular?

Specular converts screenshots, Figma frames, and sketches into working UI code. Unlike generic screenshot-to-code tools that output throwaway HTML/Tailwind, Specular:

1. **Scans your repository first.** `specular scan` statically analyzes your codebase (ts-morph + react-docgen-typescript) and builds a component map — every component, its props, variants (CVA), and design tokens — into `specular.map.json`.
2. **Constrains generation to your components.** The prompt pipeline injects the map, and generated output literally imports and composes what already exists in your repo: `import { Button } from "@/components/ui/button"`. Hallucinated imports are detected via AST validation and auto-repaired or rejected — deterministically, not by model self-reporting.
3. **Closes the loop visually.** A headless render harness (Vite + Playwright) screenshots the generated component at multiple breakpoints, computes a perceptual diff (SSIM + region analysis) against the target, and feeds structured feedback back to the model until convergence or max iterations.

**BYOK** — bring your own API key: Anthropic, OpenAI, Gemini, or local via Ollama. Everything runs locally. No telemetry, ever. See [SECURITY.md](SECURITY.md).

## Why not screenshot-to-code?

The generic problem is solved and dominated. Specular's three moats, in priority order:

| Moat | Incumbents | Specular |
|------|-----------|----------|
| Codebase-aware generation | Generic HTML/Tailwind output | Imports your actual components, validated against a scanned component map |
| Visual verification | Open-loop, one-shot generation | Closed loop: render → screenshot → SSIM diff → refine |
| React Native | Nearly unserved | v0.2 target with NativeWind/Tamagui-aware map |

## Quickstart (planned v0.1 UX)

```bash
# 1. Scan your repo (once, or on change)
npx specular scan

# 2. Generate from an image — opens local web UI
npx specular
# drop an image, pick a target directory, get a PR-ready component file

# or fully from the CLI
npx specular generate ./dashboard.png --out src/components/dashboard.tsx
```

Provider setup: see [docs/guides/providers.md](docs/guides/providers.md).

## How it works

```mermaid
flowchart LR
    A[Target image] --> P[Pipeline]
    S[specular scan] --> M[specular.map.json]
    M --> P
    P -->|generated TSX| V[Import validator / AST repair]
    V --> H[Render harness<br/>Vite + Playwright]
    H -->|screenshots| D[Perceptual diff<br/>SSIM + regions]
    D -->|structured feedback| P
    D -->|converged| O[PR-ready component]
```

Deep-dive: [docs/guides/how-the-loop-works.md](docs/guides/how-the-loop-works.md) · Full architecture: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

## Repository layout

```
packages/
  scanner/        # ts-morph + react-docgen-typescript -> specular.map.json
  pipeline/       # prompt assembly, provider adapters, streaming, import validator + auto-repair
  harness/        # isolated Vite render harness + Playwright screenshotting
  diff/           # SSIM/perceptual diff, region-level analysis -> structured feedback
  cli/            # scan / generate / serve commands
apps/
  web/            # local UI (upload, side-by-side compare, iteration timeline, accept/export)
  docs/           # docs site
evals/            # benchmark set: target images + reference repos + scoring harness
docs/             # requirements, architecture, roadmap, ADRs, guides
```

## Success criteria for v0.1

A developer runs `specular scan` on their shadcn-based Next.js repo, drops in a dashboard screenshot, and gets a component that:

- (a) imports **only** components that exist in their repo,
- (b) typechecks and lints clean,
- (c) reaches **≥85% perceptual similarity within 3 iterations** — reviewable as a normal diff.

The eval benchmark ([evals/](evals/)) is public: quality claims are reproducible, and a nightly CI run guards against regressions.

## Documentation

- [Requirements](docs/REQUIREMENTS.md) — functional/non-functional requirements, scope
- [Architecture](docs/ARCHITECTURE.md) — packages, data flow, key decisions
- [Roadmap & timeline](docs/ROADMAP.md) — milestones M1–M6 and beyond
- [Progress](docs/PROGRESS.md) — live status tracker
- [ADRs](docs/adr/) — architecture decision records
- [Provider setup](docs/guides/providers.md) — Anthropic / OpenAI / Gemini / Ollama

## Contributing

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Good first areas: new scanner framework support, new diff heuristics, eval targets. Look for [`good first issue`](https://github.com/OWNER/specular/labels/good%20first%20issue).

## License

[Apache-2.0](LICENSE) — the patent grant matters for AI tooling.
