# @specular/diff

Compares rendered screenshots to the target and tells the pipeline *what* to fix, not just *how wrong* it is.

## Responsibilities

- SSIM global similarity score — perceptual, antialiasing-tolerant (FR-LOOP-3, [ADR-0004](../../docs/adr/0004-ssim-plus-regions-for-diff.md))
- Region-level analysis: localize differences, classify heuristically (`spacing | color | missing | text | variant`)
- Emit structured feedback objects: `{ score, regions: [{ bbox, kind, hint }] }`

## Planned public API

```ts
compare(target: Image, candidate: Image): Promise<DiffResult>
```

## Contributing

Diff heuristics are a prime `good first issue` area — better segmentation, text-region weighting, layout-shift detection. Tests are fixture image pairs with expected scores/regions.

## Planned dependencies

`sharp` (or `pngjs`) + an SSIM implementation — decided at M3; pure-JS preferred if fast enough.
