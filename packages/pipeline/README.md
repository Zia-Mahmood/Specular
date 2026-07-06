# @specular/pipeline

Turns (target image + component map) into validated component code, iteratively.

## Responsibilities

- Map slicing: select map components relevant to the target (FR-GEN-1)
- Provider adapters behind one streaming interface: Anthropic → OpenAI → Gemini → Ollama (FR-GEN-2)
- **Deterministic import validation**: parse candidates with ts-morph, check every import/prop against the map, auto-repair or reject (FR-GEN-3, [ADR-0003](../../docs/adr/0003-component-map-is-the-contract.md))
- Post-processing: Prettier, user's ESLint config, typecheck in repo context (FR-GEN-4)
- Loop controller: consume diff feedback, refine until convergence/max iterations (FR-LOOP-4)
- Artifact trail per run under `.specular/runs/<id>/` (FR-GEN-5)

## Planned public API

```ts
generate(req: { image: ImageInput; map: ComponentMap; provider: ProviderConfig; loop?: LoopOptions }): AsyncIterable<RunEvent>
```

## Security invariants

Keys from env only; never persisted to artifacts/logs. Only image + map slice + candidates + feedback are sent to the provider. See [SECURITY.md](../../SECURITY.md).

## Planned dependencies

Provider SDKs (`@anthropic-ai/sdk` first), `ts-morph`, `prettier` — added at M2.
