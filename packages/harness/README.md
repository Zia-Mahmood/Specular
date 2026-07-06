# @specular/harness

Renders generated components in isolation and screenshots them.

## Responsibilities

- Throwaway Vite root that mounts a candidate component with the user's theme/tokens (FR-LOOP-1)
- Headless Playwright screenshots at configurable breakpoints — default 375/768/1440 (FR-LOOP-2)
- **Sandbox**: generated code runs only in the headless browser context; no filesystem/network beyond the dev server (FR-LOOP-5 — a security requirement, see [SECURITY.md](../../SECURITY.md))
- v0.2: react-native-web rendering for RN targets (FR-LOOP-7)
- v0.2: axe-core accessibility pass on the rendered result (FR-LOOP-6)

## Planned public API

```ts
render(req: { code: string; themeEntry: string; breakpoints?: number[] }): Promise<Screenshot[]>
```

## Planned dependencies

`vite`, `playwright` — added at M3. CI runs a smoke test (render one known component, assert stable non-empty output).
