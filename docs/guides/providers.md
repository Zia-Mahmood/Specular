# Provider setup (BYOK)

Specular never proxies your requests — your key talks directly to your chosen provider. Keys are read from environment variables (or a local, gitignored config) and are never written to logs, artifacts, or the component map.

## Anthropic (default, built first)

```bash
export ANTHROPIC_API_KEY=sk-ant-...
specular generate ./target.png --provider anthropic
```

Default model: latest Claude Sonnet-class model; override with `--model`.

## OpenAI

```bash
export OPENAI_API_KEY=sk-...
specular generate ./target.png --provider openai
```

## Google Gemini

```bash
export GEMINI_API_KEY=...
specular generate ./target.png --provider gemini
```

## Ollama (local, no key)

```bash
ollama pull <a vision-capable model>
specular generate ./target.png --provider ollama --model <model>
```

Requires a vision-capable local model; quality varies significantly — the eval benchmark reports per-provider scores.

## Figma input

Fetching frames by URL uses the Figma REST API with your personal token:

```bash
export FIGMA_TOKEN=figd_...
specular generate "https://www.figma.com/design/<file>?node-id=<id>"
```

## Config file

Per-project defaults live in `specular.config.json` (provider, model, threshold, breakpoints). Keys do **not** belong in this file — env vars only.

## Choosing a provider

The loop is vision-heavy: the model must read a target image and diff feedback. Larger multimodal models converge in fewer iterations, usually costing *less* overall despite higher per-call price. Benchmark scores per provider are published with each release (see `evals/`).
