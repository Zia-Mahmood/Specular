# How the loop works

The closed generation loop is Specular's second moat. This is the end-to-end walkthrough of one `specular generate` run.

## 0. Preconditions

`specular scan` has produced `specular.map.json`. A provider is configured ([providers.md](providers.md)).

## 1. Slice the map

The full map is too large (and too distracting) for a prompt. The pipeline selects components likely relevant to the target image — heuristics on names, descriptions, and detected UI patterns (nav, table, card, form...). The slice, the design tokens, and the target image become the generation context.

## 2. Generate a candidate

The provider adapter streams a TSX candidate. The prompt hard-constrains composition: *only* components from the slice, *only* tokens from the theme, imports exactly as listed in the map.

## 3. Validate imports (deterministic)

The candidate is parsed with ts-morph. Every import specifier and component usage is checked against the map — not against the model's claims. Unknown component? A structured violation ("`FancyCard` does not exist; closest matches: `Card`, `CardHeader`") is fed back for repair. After K failed repairs the run aborts loudly. Valid code proceeds to formatting (Prettier), linting (user's ESLint config, autofix), and a typecheck in the user's repo context.

## 4. Render

An isolated Vite harness mounts the component with the user's theme imported. Playwright screenshots it headlessly at each configured breakpoint (default 375 / 768 / 1440). Generated code never touches the user's app and runs only inside the headless browser sandbox.

## 5. Diff

`packages/diff` compares each screenshot to the target:

- **SSIM** gives the global perceptual similarity score (tolerant of antialiasing/font noise).
- **Region analysis** localizes differences and classifies them: `{ bbox, kind: "spacing" | "color" | "missing" | "text" | "variant", hint: "header spacing too large" }`.

## 6. Refine or stop

- similarity ≥ threshold (default **85%**) → converged, done.
- iterations = max (default **3**) → stop, return best iteration with its score.
- otherwise → the region feedback becomes a refine prompt ("reduce header padding; button appears to use `default` variant, target looks like `outline`") and the loop returns to step 2.

## 7. Artifact trail

Every run writes `.specular/runs/<id>/`: the input image, map slice, and per-iteration candidate code, screenshots, diff data, and feedback. Uses: debugging ("why did it pick that component?"), reproducibility, and recycling good runs into `evals/` cases. The directory is gitignored — screenshots may contain proprietary UI.

## Tuning knobs

| Knob | Default | Notes |
|------|---------|-------|
| `threshold` | 0.85 | SSIM convergence target |
| `maxIterations` | 3 | Cost/quality tradeoff |
| `breakpoints` | 375, 768, 1440 | px widths |
| `repairAttempts` (K) | 2 | Import-repair round-trips before hard failure |

Defaults were chosen for the v0.1 benchmark; the eval suite (M5) is where they get tuned empirically.
