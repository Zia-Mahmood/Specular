# Specular — Architecture

## Overview

Specular is a pnpm-workspace monorepo of five packages composed by a CLI, plus a local web UI. The system has one central contract — `specular.map.json` — and one central control flow: the closed generation loop.

```mermaid
flowchart TB
    subgraph scan [One-time / on change]
        R[(User repo)] --> SC[scanner]
        SC --> MAP[specular.map.json]
    end

    subgraph loop [Generation loop — max N iterations]
        IMG[Target image<br/>screenshot / Figma URL / sketch] --> PIPE[pipeline]
        MAP --> PIPE
        PIPE -->|candidate TSX| VAL[Import validator<br/>AST, deterministic]
        VAL -->|violations| PIPE
        VAL -->|valid code| HARN[harness<br/>Vite + Playwright]
        HARN -->|screenshots @ breakpoints| DIFF[diff<br/>SSIM + region analysis]
        DIFF -->|structured feedback| PIPE
    end

    DIFF -->|similarity ≥ threshold| OUT[PR-ready component<br/>written to repo]
    PIPE -.-> TRAIL[(.specular/runs/&lt;id&gt;/<br/>artifact trail)]
```

## Packages

### `packages/scanner` — the component map is the product

Static analysis only (never executes repo code). ts-morph walks the project; react-docgen-typescript extracts prop docs; a CVA extractor enumerates variants; token extractors read Tailwind config + CSS custom properties. Handles tsconfig path aliases, barrel files, and monorepo workspaces — import paths in the map are exactly what the user would write.

Output: `specular.map.json`, schema-versioned, deterministically ordered (git-diff friendly). This file is the contract every other package consumes. Invest scanner effort disproportionately; see [ADR-0003](adr/0003-component-map-is-the-contract.md).

### `packages/pipeline` — prompt assembly + providers + validation

- **Map slicing:** the whole map doesn't fit (or belong) in a prompt. A retrieval step selects components relevant to the target image (name/description/token heuristics first; embeddings later if needed).
- **Provider adapters:** one interface (`generate(request): AsyncIterable<chunk>`), implementations for Anthropic, OpenAI, Gemini, Ollama. BYOK via env vars. Anthropic first.
- **Import validator:** parses generated code with ts-morph; every import specifier must resolve against the map. Violations produce a structured repair prompt; after K failed repairs the run errors loudly. Deterministic post-processing — the model is never trusted to self-report (see [ADR-0003](adr/0003-component-map-is-the-contract.md)).
- **Post-processing:** Prettier format, ESLint (user's config) with autofix, typecheck in the user's repo context.
- **Artifact trail:** every run persists inputs, map slice, each iteration (code, screenshot, diff, feedback) to `.specular/runs/<id>/`. Debuggability + free eval cases.

### `packages/harness` — isolated rendering

A throwaway Vite root that mounts the generated component with the user's theme/tokens imported, served headlessly, screenshotted by Playwright at breakpoints (375/768/1440 default). Sandboxing is a security requirement: generated code runs in a headless browser context with no access beyond the dev server ([SECURITY.md](../SECURITY.md)). React Native (v0.2) renders through react-native-web in the same harness shape.

### `packages/diff` — perceptual diff → structured feedback

SSIM for the global similarity score; region-level analysis (grid/segmentation) to localize *where* it differs and heuristically *what kind* of difference (spacing, color/variant, missing element, text). Output is a feedback object the pipeline turns into a refine prompt — a number alone can't steer a model. See [ADR-0004](adr/0004-ssim-plus-regions-for-diff.md).

### `packages/cli` — `specular scan | generate | serve`

Thin composition layer over the packages. `serve` hosts `apps/web` locally.

### `apps/web` — local UI

Upload/paste image or Figma URL → pick target directory → watch the iteration timeline live (candidate, screenshot, diff overlay per iteration) → accept/export writes the file into the repo. Talks to the CLI's local server; nothing leaves the machine.

### `evals/` — the benchmark is the marketing

Target images × reference repos × scoring harness (similarity, import validity, typecheck/lint). Run nightly in CI; scores tracked in JSON to catch quality regressions; published in the README.

## Data flow contracts

| Artifact | Producer → Consumer | Notes |
|----------|--------------------|-------|
| `specular.map.json` | scanner → pipeline, web | Schema-versioned; the single grounding source |
| Candidate code | pipeline → validator → harness | TSX string + metadata |
| Screenshot set | harness → diff | PNG per breakpoint |
| Feedback object | diff → pipeline | `{score, regions: [{bbox, kind, hint}]}` |
| Artifact trail | pipeline → disk, web, evals | `.specular/runs/<id>/` |

## Key decisions (ADR index)

1. [ADR-0001](adr/0001-record-architecture-decisions.md) — record decisions as ADRs
2. [ADR-0002](adr/0002-pnpm-monorepo.md) — pnpm workspaces monorepo
3. [ADR-0003](adr/0003-component-map-is-the-contract.md) — `specular.map.json` as central contract; AST validation over model self-reporting
4. [ADR-0004](adr/0004-ssim-plus-regions-for-diff.md) — SSIM + region analysis; Playwright rendering
5. [ADR-0005](adr/0005-byok-local-first-no-telemetry.md) — BYOK, local-first, zero telemetry
