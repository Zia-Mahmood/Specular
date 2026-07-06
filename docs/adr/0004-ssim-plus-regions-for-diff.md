# ADR-0004: SSIM + region analysis for visual diff; Playwright + isolated Vite for rendering

**Status:** Accepted · **Date:** 2026-07-06

## Context

The closed loop needs (a) a rendering method that reflects the user's real theme, and (b) a diff signal a model can act on. Pixel-exact diffs (pixelmatch alone) are brittle to antialiasing and font rendering; a single global score can't steer refinement.

## Decision

- **Rendering:** an isolated Vite root importing the user's theme/tokens, screenshotted headlessly by Playwright at breakpoints (375/768/1440 default). Sandboxed: generated code runs only in the headless browser context.
- **Diff:** SSIM for the global convergence score (perceptual, antialiasing-tolerant), plus region-level analysis that localizes differences and classifies them heuristically (spacing, color/variant, missing element, text) into structured feedback objects. The refine prompt is built from regions, not the score.
- Convergence: stop at similarity ≥ threshold (default 85%) or max iterations (default 3).

## Consequences

- Playwright is a heavyweight dependency (browser download) — accepted; it is also the ecosystem standard and needed for CI smoke tests.
- Region classification heuristics will be imperfect; they are isolated in `packages/diff` and are a prime `good first issue` surface.
- SSIM thresholds need tuning per benchmark (M5); the eval suite exists to do this empirically.
