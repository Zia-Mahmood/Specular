# Specular evals

The public benchmark behind every quality claim: **"X% pixel similarity using your own components."** Built in M5 (FR-EVAL-1..3); runs nightly in CI; scores tracked in `scores/` to catch regressions.

## Layout

```
targets/    # target images (25+), grouped by category (dashboard, form, landing, ...)
repos/      # 3 reference repos (git submodules or fetch scripts) the targets are generated against
scores/     # tracked JSON score history — the nightly run appends here
```

## Scoring dimensions (per target × repo × provider)

| Metric | Meaning |
|--------|---------|
| similarity | final SSIM score after ≤3 iterations |
| import-validity | % runs importing only map components (must be 100 — hard gate) |
| typecheck / lint | pass rate in the reference repo |
| iterations-to-converge | cost proxy |

## Contributing a target

An eval case = target image + which reference repo + expected-difficulty note. Great `good first issue`: real-world screenshots (rights-cleared) that stress tables, charts, dense forms, dark mode.

## Running

```bash
pnpm eval           # full benchmark (needs a provider key — BYOK applies to evals too)
```
