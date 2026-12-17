# Spec 001: Support Operations Console

Status: accepted
Verification: `pnpm typecheck`, `pnpm test`, `pnpm build`

## Requirements

- **AC-001.1** `lib/data.ts` queries configured live endpoints first and falls back to `public/data/<service>/` fixtures when absent or failing.
- **AC-001.2** Each service rail (`RagCard`, `AgentCard`, `TriageCard`) renders inline results along with an explicit `LIVE` or `FIXTURE` source badge.
- **AC-001.3** Markdown and SSE stream parsers are covered by Vitest unit tests (`pnpm test`).
- **AC-001.4** Static export completes with zero TypeScript or lint errors in CI.
