# Specular — Progress Tracker

Live status against [ROADMAP.md](ROADMAP.md). Update this file in the same PR as the work it reflects. Legend: ⬜ not started · 🟨 in progress · ✅ done.

**Last updated:** 2026-07-06

## Phase 0 — Project setup

| Item | Status |
|------|--------|
| Project brief | ✅ |
| Requirements, architecture, roadmap, ADRs | ✅ |
| Open-source standards (LICENSE, CoC, CONTRIBUTING, SECURITY, templates) | ✅ |
| Monorepo scaffolding (pnpm workspaces, CI skeleton) | ✅ |
| GitHub repo, Discussions, labels (`good first issue`) | ⬜ |

## M1 — Scanner (Jul 6 – Jul 19)

| Item | Status |
|------|--------|
| ts-morph project loader (tsconfig paths, monorepo roots) | ⬜ |
| Component + prop extraction (react-docgen-typescript) | ⬜ |
| CVA variant extraction | ⬜ |
| Tailwind + CSS custom property token extraction | ⬜ |
| Barrel-file / workspace import-path resolution | ⬜ |
| `specular.map.json` schema v1 + deterministic serializer | ⬜ |
| Golden-file tests on 5 OSS repos | ⬜ |

## M2 — Pipeline (Jul 20 – Aug 2)

| Item | Status |
|------|--------|
| Provider adapter interface + Anthropic adapter (streaming) | ⬜ |
| Map slicing (relevance retrieval) | ⬜ |
| Prompt assembly | ⬜ |
| AST import validator + auto-repair loop | ⬜ |
| Prettier/ESLint/typecheck post-processing | ⬜ |
| Artifact trail (`.specular/runs/`) | ⬜ |

## M3 — Closed loop (Aug 3 – Aug 16)

| Item | Status |
|------|--------|
| Isolated Vite render harness | ⬜ |
| Playwright screenshots at breakpoints | ⬜ |
| SSIM scoring | ⬜ |
| Region-level analysis → structured feedback | ⬜ |
| Loop controller (threshold / max iterations) | ⬜ |
| End-to-end convergence on a known example | ⬜ |

## M4 — Web UI (Aug 17 – Aug 30)

| Item | Status |
|------|--------|
| Local server in CLI (`specular serve`) | ⬜ |
| Upload + Figma URL input | ⬜ |
| Side-by-side compare + diff overlay | ⬜ |
| Iteration timeline | ⬜ |
| Accept/export → write to repo | ⬜ |

## M5 — Evals (Aug 31 – Sep 13)

| Item | Status |
|------|--------|
| Benchmark set: 25 targets × 3 repos | ⬜ |
| Scoring harness (similarity, import validity, typecheck/lint) | ⬜ |
| Nightly eval CI + tracked scores JSON | ⬜ |
| Loop tuning against benchmark | ⬜ |
| README results table | ⬜ |

## M6 — Launch (Sep 14 – Sep 27)

| Item | Status |
|------|--------|
| OpenAI / Gemini / Ollama adapter parity | ⬜ |
| Docs site content complete | ⬜ |
| Demo video / before-after GIF | ⬜ |
| v0.1 release (changesets) | ⬜ |
