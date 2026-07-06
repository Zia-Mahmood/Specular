# Specular — Roadmap & Timeline

12-week plan to v0.1 launch, starting **2026-07-06**. Dates are targets, not promises; [PROGRESS.md](PROGRESS.md) tracks actual status.

## v0.1 milestones

| Milestone | Window | Goal | Exit criteria |
|-----------|--------|------|---------------|
| **M1 — Scanner** | Jul 6 – Jul 19 | Component map extraction | Correct `specular.map.json` (components, props, CVA variants, tokens) on 5 real-world OSS repos (shadcn templates, Taxonomy, etc.), with golden-file tests |
| **M2 — Pipeline** | Jul 20 – Aug 2 | Grounded generation | Prompt assembly with map slicing; Anthropic adapter (streaming); AST import validator with auto-repair; formatted/lint-clean output |
| **M3 — Closed loop** | Aug 3 – Aug 16 | Render + diff + iterate | Vite/Playwright harness; SSIM + region feedback; end-to-end loop converging on a known example |
| **M4 — Web UI** | Aug 17 – Aug 30 | Local UI | Upload, side-by-side + diff overlay, iteration timeline, export/write-to-repo |
| **M5 — Evals** | Aug 31 – Sep 13 | Benchmark & tuning | 25 targets × 3 repos scored; loop tuned; results table in README; nightly eval CI |
| **M6 — Launch** | Sep 14 – Sep 27 | Parity & polish | Ollama/Gemini/OpenAI parity; docs complete; demo video; **v0.1 release** |

## v0.2 — React Native (Q4 2026)

- RN component map: NativeWind/Tamagui-aware scanning (FR-SCAN-11)
- react-native-web render harness for diffing (FR-LOOP-7)
- Usage-example mining to few-shot idiomatic composition (FR-SCAN-8)
- Incremental scan / watch mode with cache (FR-SCAN-9)
- Storybook stories as variant/usage source (FR-SCAN-10)
- Token-mismatch repair — literals mapped to nearest design token (FR-GEN-6)
- Accessibility gate via axe-core in the harness (FR-LOOP-6)
- Generation rationale as PR-description material (FR-GEN-7)

## vNext / exploration backlog

Unscheduled; promotion requires an issue + rough design (and an ADR if architectural):

- **MCP server** (`specular mcp`) — let coding agents drive scan/generate directly (FR-CLI-3)
- **VS Code extension** (FR-CLI-4)
- **Figma plugin** (v0.1 is fetch-by-URL only)
- **Multi-frame flows** — generate several screens sharing layout/state
- **Vue / Svelte scanners** behind the same map schema (FR-SCAN-12)
- **Video / screen-recording input**
- Embedding-based map slicing if heuristic retrieval proves insufficient

## Explicit non-goals

Hosted service, telemetry of any kind, fine-tuned/custom models, replacing designers or design review.
