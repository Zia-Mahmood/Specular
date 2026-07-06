# Project Brief: Specular

**Repo name:** `specular`
**Tagline:** Design-to-code that writes code the way *your* codebase does — real imports of your real components, verified by a visual diff loop.
**License:** Apache-2.0 (patent grant matters for AI tooling)

---

## 1. One-paragraph summary

Specular converts screenshots, Figma frames, and sketches into working UI code — but unlike screenshot-to-code (72K+ stars) and similar tools that output generic HTML/Tailwind, Specular first **statically analyzes the user's repository** to build a component map (every component, its props, variants, and design tokens), then constrains generation so output literally imports and composes the user's existing components (`import { Button } from "@/components/ui/button"`). A self-correcting loop renders the result headlessly, screenshots it, computes a visual diff against the target, and iterates until convergence. BYOK (bring your own API key: Anthropic/OpenAI/Gemini/local via Ollama). Targets React first, React Native second — the mobile target is nearly unserved by incumbents.

## 2. Positioning: do NOT build another generic screenshot-to-code

The generic problem is solved and dominated. Specular's three moats, in priority order:

1. **Codebase-aware generation.** A `specular scan` step uses ts-morph + react-docgen-typescript to extract components, prop types, variants (CVA), and Tailwind/theme tokens into a `specular.map.json`. The prompt pipeline injects this map and validates generated imports against it — hallucinated components are auto-repaired or rejected.
2. **Closed-loop visual verification.** Playwright renders the generated component in an isolated harness, screenshots at multiple breakpoints, computes perceptual diff (SSIM + region analysis) vs. target, and feeds structured feedback ("header spacing too large, button variant mismatch") back to the model. Stop on convergence threshold or max iterations. Incumbents generate open-loop.
3. **React Native output.** Same pipeline, RN component map (NativeWind/Tamagui aware), rendered for diffing via react-native-web harness.

## 3. MVP scope (v0.1)

- CLI + local web UI (`npx specular`): drop an image, pick a target directory in your repo, get a PR-ready component file.
- `specular scan`: component/prop/token extraction for React + TypeScript projects (shadcn/CVA/Tailwind first-class).
- Generation pipeline with component-map grounding + import validation/repair.
- Visual diff loop: render → screenshot → SSIM diff → refine (max 3 iterations default).
- Providers: Anthropic, OpenAI, Gemini, Ollama. Provider-agnostic adapter layer.
- Output: single component or full page, TypeScript, formatted, ESLint-clean.

**Out of scope for MVP:** Figma plugin (fetch-by-URL only), React Native (v0.2), video/screen-recording input, hosted service.

## 4. Architecture

```
Monorepo (pnpm workspaces)
packages/
  scanner/        # ts-morph + react-docgen-typescript -> specular.map.json (components, props, variants, tokens)
  pipeline/       # prompt assembly, provider adapters, streaming, import validator + auto-repair
  harness/        # isolated Vite render harness + Playwright screenshotting
  diff/           # SSIM/perceptual diff, region-level analysis -> structured feedback objects
  cli/            # scan / generate / serve commands
apps/
  web/            # local UI (upload, side-by-side compare, iteration timeline, accept/export)
  docs/           # docs site
evals/            # benchmark set: target images + reference repos + scoring harness (critical for quality claims)
```

Key technical decisions:
- The component map is the product. Invest scanner effort disproportionately; support monorepos and barrel files.
- Import validation is deterministic post-processing (AST), not model self-reporting.
- Every generation run stores an artifact trail (inputs, map slice, iterations, diffs) for debuggability and eval reuse.
- Publish the eval benchmark publicly — "X% pixel similarity using your own components" is the marketing.

## 5. Milestones

- **M1 (weeks 1–2):** Scanner: component map extraction on 5 real-world OSS repos (shadcn templates, Taxonomy, etc.).
- **M2 (weeks 3–4):** Generation pipeline with map grounding + import validator; provider adapters (Anthropic first).
- **M3 (weeks 5–6):** Render harness + screenshot + SSIM diff; closed loop end-to-end.
- **M4 (weeks 7–8):** Local web UI: upload, side-by-side + diff overlay, iteration timeline, export/write-to-repo.
- **M5 (weeks 9–10):** Eval benchmark (25 targets × 3 repos), tune loop, publish results in README.
- **M6 (weeks 11–12):** Ollama/Gemini/OpenAI parity, docs, demo video, launch. v0.2 = React Native target.

## 6. Open-source standards (mandatory)

- Apache-2.0 `LICENSE`, `README.md` (before/after GIF, benchmark table, BYOK setup), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` (Contributor Covenant), `SECURITY.md` (esp. handling of user code/keys — everything stays local, no telemetry).
- Conventional Commits + changesets; semantic versioning.
- GitHub Actions: lint, typecheck, unit tests (Vitest), scanner golden-file tests, harness smoke test; nightly eval run posting scores to a tracked JSON (guard against quality regressions).
- Issue/PR templates, Discussions, `good first issue` labels (new scanner framework support, new diff heuristics).
- Docs: architecture overview, "how the loop works" deep-dive, provider setup guides, ADRs in `docs/adr/`.

## 7. Success criteria for v0.1

A developer runs `specular scan` on their shadcn-based Next.js repo, drops in a dashboard screenshot, and gets a component that (a) imports only components that exist in their repo, (b) typechecks and lints clean, and (c) reaches ≥85% perceptual similarity within 3 iterations — reviewable as a normal diff.
