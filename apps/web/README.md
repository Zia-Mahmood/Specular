# specular-web

Local web UI served by `specular serve` (M4). Never deployed — runs on localhost against the CLI's local server.

## Screens (FR-WEB-1)

1. **Input** — drop/paste an image or Figma URL; pick target directory in the repo
2. **Run view** — live iteration timeline; per iteration: candidate code, rendered screenshot, diff overlay vs target
3. **Compare** — side-by-side target vs result with region highlights from `@specular/diff`
4. **Accept/export** — write the component file into the repo (a normal git diff from there)

Stack decided at M4 (likely Vite + React — dogfooding our own render stack).
