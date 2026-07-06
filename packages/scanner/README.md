# @specular/scanner

Statically analyzes a TypeScript React repo into `specular.map.json` — every component, its props, variants (CVA), and design tokens. **The component map is the product** ([ADR-0003](../../docs/adr/0003-component-map-is-the-contract.md)); this package gets disproportionate investment.

## Responsibilities

- Load the project via ts-morph, honoring tsconfig path aliases and monorepo workspaces (FR-SCAN-1..5)
- Extract components + prop signatures (react-docgen-typescript), CVA variants, Tailwind/CSS-variable tokens
- Resolve barrel files to the import path a user would actually write
- Emit schema-versioned, deterministically ordered `specular.map.json` (FR-SCAN-6/7)
- **Never execute repo code** — purely static (security requirement)

## Planned public API

```ts
scan(options: { rootDir: string; tsconfigPath?: string }): Promise<ComponentMap>
// plus the ComponentMap schema types + a versioned JSON serializer
```

## Planned dependencies

`ts-morph`, `react-docgen-typescript` — added when M1 implementation starts.

## Testing

Golden-file tests: fixture repos in, expected map JSON out, on ≥5 real-world OSS repo shapes (shadcn templates, Taxonomy, barrel-file monorepos).
