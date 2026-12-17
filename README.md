# Support Ops Dashboard

Unified Next.js operations console for RAG search, agent trajectory replay, and support ticket triage. Each service works inline on one page and labels its data source explicitly as `LIVE` or `FIXTURE`.

Live demo: https://tiagoccepp.github.io/support-ops-dashboard/ (zero config; recorded fixtures ship in `public/data/`).

## Panels

| Panel | Behavior |
|---|---|
| RAG card | Query documents, inspect cited answers and abstention reasons |
| Agent card | Replay multi-agent trajectories step by step (handoffs, tool calls, final reply) |
| Triage card | Inspect ticket queue, confidence scores, and approve/override actions |
| Status strip | Shows `LIVE` vs `FIXTURE` per service |
| Churn card | Links to the companion churn-prediction model |

`lib/data.ts` reads `NEXT_PUBLIC_API_RAG`, `NEXT_PUBLIC_API_AGENT`, and `NEXT_PUBLIC_API_TICKETS` at build time and falls back to recorded JSON fixtures under `public/data/<service>/` when unset.

## Running locally

```bash
pnpm install
pnpm dev          # http://localhost:3000 (fixture mode)
pnpm typecheck
pnpm lint
pnpm test
pnpm build
python scripts/check_secrets.py
```

## Stack

Next.js 16 (static export), React 19, TypeScript, Tailwind CSS v4, Vitest, Oxlint.

## Repository layout

```text
specs/         behavior specification (001)
docs/          constitution and traceability
app/           overview page and layout
components/    RagCard, AgentCard, TriageCard, StatusStrip, ChurnCard
lib/           live/fixture data layer, markdown and SSE helpers
public/data/   recorded fixtures
scripts/       secret scanner
```

MIT License. See [LICENSE](LICENSE).
