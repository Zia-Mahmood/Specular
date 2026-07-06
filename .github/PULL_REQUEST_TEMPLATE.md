## What & why

<!-- Link the issue: Fixes #123. One paragraph on what this changes and why. -->

## Type

- [ ] feat / fix / docs / test / refactor / perf / chore (Conventional Commit title)
- [ ] Changeset added (`pnpm changeset`) — required for user-facing changes
- [ ] ADR added/updated — required for architectural changes

## Checklist

- [ ] `pnpm lint && pnpm typecheck && pnpm test` pass locally
- [ ] Tests added/updated (scanner changes: golden files; diff changes: fixture pairs)
- [ ] No new dependency, or its necessity is justified below
- [ ] No telemetry, no key persistence, harness stays sandboxed (see SECURITY.md)
- [ ] `docs/PROGRESS.md` updated if this completes a roadmap item
