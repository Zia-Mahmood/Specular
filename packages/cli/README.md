# specular (CLI)

The published entrypoint — thin composition over the workspace packages.

## Commands (planned, FR-CLI-1/2)

```bash
specular scan                                  # repo -> specular.map.json
specular generate <image|figma-url> [--out p]  # image -> validated component via the loop
specular serve                                 # launch the local web UI (apps/web)
```

Config: `specular.config.json` (provider, model, threshold, breakpoints). Keys via env vars only — see [docs/guides/providers.md](../../docs/guides/providers.md).

## Future

`specular mcp` — expose scan/generate as MCP tools for coding agents (FR-CLI-3, vNext).
