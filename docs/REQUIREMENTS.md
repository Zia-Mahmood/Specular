# Specular — Requirements

Source of truth for scope. Derived from [specular-BRIEF.md](../specular-BRIEF.md); anything here marked *(added)* extends the brief. Priorities: **P0** = required for v0.1, **P1** = v0.2, **P2** = vNext/backlog.

## 1. Vision

Design-to-code that writes code the way *your* codebase does. Input: screenshot / Figma frame / sketch. Output: a PR-ready TypeScript component that imports only components that exist in the user's repo, verified against the target by a closed visual-diff loop. Local-first, BYOK, zero telemetry.

## 2. Users & primary user story

- **Frontend dev on a design-system codebase (shadcn/Next.js)** — the P0 persona. "I get a Figma/screenshot of a page; I want the boring 80% scaffolded with *our* components so I review a diff instead of hand-porting boxes."
- **Design-system maintainer** — wants generated code to *increase* design-system adoption instead of bypassing it.
- **React Native dev (P1)** — nearly unserved by existing tools.

## 3. Functional requirements

### FR-SCAN — Scanner (`packages/scanner`) — *the component map is the product*

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-SCAN-1 | `specular scan` statically extracts all exported React components from a TS/TSX repo using ts-morph + react-docgen-typescript. Purely static — never executes repo code. | P0 |
| FR-SCAN-2 | For each component: name, import path (as the user would import it, respecting tsconfig path aliases), prop types, required/optional, defaults, JSDoc description. | P0 |
| FR-SCAN-3 | Extract CVA variants (shadcn-style) as enumerated variant/size options. | P0 |
| FR-SCAN-4 | Extract design tokens: Tailwind config (colors, spacing, radii, fonts) and CSS custom properties in the theme entrypoint. | P0 |
| FR-SCAN-5 | Resolve barrel files and monorepo workspace packages to canonical import paths. | P0 |
| FR-SCAN-6 | Output a versioned `specular.map.json` (schema version field; forward-compatible readers). | P0 |
| FR-SCAN-7 | Deterministic output (stable ordering) so the map diffs cleanly in git. | P0 |
| FR-SCAN-8 | *(added)* Usage-example mining: for each component, extract up to N real usage snippets from the repo to few-shot the model with idiomatic composition. | P1 |
| FR-SCAN-9 | *(added)* Incremental scan / `--watch`: re-scan only changed files, backed by a content-hash cache. | P1 |
| FR-SCAN-10 | *(added)* Storybook detection: stories used as an additional source of variants and canonical usage. | P1 |
| FR-SCAN-11 | React Native support: NativeWind/Tamagui-aware extraction. | P1 |
| FR-SCAN-12 | *(added)* Vue/Svelte scanners behind the same map schema. | P2 |

### FR-GEN — Generation pipeline (`packages/pipeline`)

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-GEN-1 | Assemble prompts from: target image, relevant component-map slice (retrieval by visual/semantic relevance, not the whole map), design tokens, and user instructions. | P0 |
| FR-GEN-2 | Provider adapters: Anthropic (first), OpenAI, Gemini, Ollama — behind one provider-agnostic interface with streaming. | P0 |
| FR-GEN-3 | **Import validation is deterministic post-processing (AST), not model self-reporting**: every import in generated code is checked against the map; unknown components trigger auto-repair (re-prompt with the violation) or rejection after K attempts. | P0 |
| FR-GEN-4 | Output is TypeScript, Prettier-formatted, ESLint-clean against the *user's* config, and typechecks in the user's repo context. | P0 |
| FR-GEN-5 | Every run stores an artifact trail: inputs, map slice, each iteration's code/screenshot/diff, final result — under `.specular/runs/<id>/` (gitignored). | P0 |
| FR-GEN-6 | *(added)* Token-mismatch repair: literal colors/spacing not in the theme are flagged and mapped to the nearest design token. | P1 |
| FR-GEN-7 | *(added)* Generation rationale: a short "why these components" note attached to each run, shown in the web UI and usable as a PR description. | P1 |

### FR-LOOP — Render harness & visual diff (`packages/harness`, `packages/diff`)

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-LOOP-1 | Isolated Vite harness renders the generated component with the user's theme/tokens, without touching the user's app. | P0 |
| FR-LOOP-2 | Playwright screenshots at configurable breakpoints (default: 375, 768, 1440). | P0 |
| FR-LOOP-3 | Perceptual diff: SSIM + region-level analysis producing **structured feedback objects** ("header spacing too large", "button variant mismatch"), not just a score. | P0 |
| FR-LOOP-4 | Loop controller: iterate generate → render → diff until similarity ≥ threshold (default 85%) or max iterations (default 3). | P0 |
| FR-LOOP-5 | Harness executes generated code **sandboxed**: isolated Vite root, headless browser context, no network beyond the dev server. | P0 |
| FR-LOOP-6 | *(added)* Accessibility gate: run axe-core against the rendered result; violations reported alongside the visual diff (non-blocking in v0.1). | P1 |
| FR-LOOP-7 | React Native rendering via react-native-web harness for diffing. | P1 |

### FR-CLI / FR-WEB — Interfaces (`packages/cli`, `apps/web`)

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-CLI-1 | `npx specular scan` / `generate <image> --out <path>` / `serve` (launches local web UI). | P0 |
| FR-CLI-2 | Figma input by URL (frame fetch via Figma REST API with user's token). No Figma plugin in v0.1. | P0 |
| FR-WEB-1 | Local web UI: image upload, target-directory picker, side-by-side compare with diff overlay, iteration timeline, accept/export (write file into repo). | P0 |
| FR-CLI-3 | *(added)* `specular mcp`: expose scan/generate as MCP tools so coding agents (Claude Code etc.) can drive Specular. | P2 |
| FR-CLI-4 | *(added)* VS Code extension wrapping the CLI. | P2 |

### FR-EVAL — Evaluation (`evals/`)

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-EVAL-1 | Public benchmark: ≥25 target images × 3 reference repos, with a scoring harness (similarity %, import validity, typecheck/lint pass). | P0 |
| FR-EVAL-2 | Nightly CI eval run posts scores to a tracked JSON; regressions beyond a tolerance fail the run. | P0 |
| FR-EVAL-3 | Results published in the README ("X% pixel similarity using your own components"). | P0 |

## 4. Non-functional requirements

| ID | Requirement |
|----|-------------|
| NFR-1 | **Privacy:** local-first; only the configured LLM provider receives data (image + map slice + candidates). Zero telemetry. Keys never persisted into artifacts/logs. See [SECURITY.md](../SECURITY.md). |
| NFR-2 | **Performance:** `scan` on a ~500-component repo ≤ 60 s cold; a full 3-iteration generate ≤ 5 min wall-clock (model latency dominates). |
| NFR-3 | **Determinism where possible:** scanning and import validation are deterministic; only model calls are stochastic. |
| NFR-4 | **Portability:** macOS/Linux/Windows; Node ≥ 20. Playwright is the only heavyweight dependency. |
| NFR-5 | **Quality gates:** TS strict, ESLint, Vitest unit tests, scanner golden files, harness smoke test — all in CI on every PR. |
| NFR-6 | **Debuggability:** every run reproducible from its artifact trail; artifact trails reusable as eval cases. |

## 5. Out of scope (v0.1)

Figma plugin (URL fetch only) · React Native (v0.2) · video/screen-recording input · hosted service · fine-tuning/custom models · non-React frameworks.

## 6. Acceptance criteria (v0.1 definition of done)

On a shadcn-based Next.js repo, given a dashboard screenshot, Specular produces a component that:

1. imports only components present in `specular.map.json`;
2. typechecks and lints clean in the user's repo;
3. reaches ≥85% perceptual similarity within 3 iterations;
4. is written to the chosen directory and reviewable as a normal git diff;
5. the entire benchmark result is reproducible via `pnpm eval` and published.
