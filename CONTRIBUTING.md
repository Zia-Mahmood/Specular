# Contributing to Specular

Thanks for your interest! This project is pre-alpha — the fastest way to help is to pick a milestone task from [docs/PROGRESS.md](docs/PROGRESS.md) or an issue labeled `good first issue`.

## Development setup

Prerequisites: **Node.js ≥ 20**, **pnpm ≥ 9** (`corepack enable`).

```bash
git clone https://github.com/OWNER/specular
cd specular
pnpm install
pnpm build        # builds all packages
pnpm test         # runs all tests (Vitest)
pnpm lint
pnpm typecheck
```

The repo is a pnpm workspace monorepo. Each package under `packages/` has its own README describing its responsibility and public API.

## Workflow

1. **Discuss first for non-trivial changes.** Open an issue or a Discussion before large PRs. Architecture changes need an ADR (see [docs/adr/](docs/adr/)).
2. Fork, branch from `main`: `feat/scanner-vue-support`, `fix/diff-antialiasing`.
3. Write tests. Scanner changes require **golden-file tests** (fixture repo in, expected `specular.map.json` out). Diff changes require fixture image pairs with expected scores.
4. Run `pnpm lint && pnpm typecheck && pnpm test` before pushing — CI runs the same.
5. Add a **changeset** for user-facing changes: `pnpm changeset` (we use [changesets](https://github.com/changesets/changesets) + semantic versioning).
6. Open a PR using the template. Keep PRs focused; one logical change each.

## Commit convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(scanner): support barrel-file re-exports
fix(diff): ignore antialiasing noise in region analysis
docs: add Ollama setup guide
chore(ci): cache playwright browsers
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`, `ci`. Scope = package name when applicable.

## Where help is most wanted

| Area | Examples | Difficulty |
|------|----------|-----------|
| Scanner framework support | Storybook story detection, Tamagui, panda-css tokens, Vue/Svelte (vNext) | medium |
| Diff heuristics | better region segmentation, text-region OCR weighting, layout-shift detection | medium–hard |
| Eval targets | contribute a (screenshot, reference repo) pair to `evals/` | easy |
| Provider adapters | new BYOK providers, streaming edge cases | easy–medium |
| Docs | guides, troubleshooting, ADR gaps | easy |

## Testing philosophy

- **Unit tests (Vitest)** everywhere; fast, no network.
- **Golden files** for the scanner — the component map is the product; regressions here are the worst regressions.
- **Harness smoke test** in CI: render one known component, screenshot it, assert non-empty stable output.
- **Nightly evals** run the full benchmark and post scores to a tracked JSON — quality regressions fail loudly. Don't fear the nightly; it's there so you don't have to hand-verify visual quality on every PR.

## Code style

Enforced by ESLint + Prettier via `pnpm lint`. TypeScript strict mode. No default exports in packages. Keep dependencies minimal — prefer the standard library and existing workspace deps; adding a new dependency needs justification in the PR description.

## Code of Conduct

Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md) (Contributor Covenant).

## License

By contributing you agree your contributions are licensed under [Apache-2.0](LICENSE).
