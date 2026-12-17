# Constitution

1. **Honest source attribution.** Every service panel displays whether data comes from a live backend (`LIVE`) or recorded fixtures (`FIXTURE`).
2. **Zero-config fallback.** When backend URLs are absent or unreachable, the console renders recorded fixtures cleanly without broken states.
3. **Static export integrity.** The console builds cleanly to static assets (`next build`) with strict TypeScript checking and automated tests.
4. **No secrets in client bundles.** Only public `NEXT_PUBLIC_*` base URLs enter the frontend build; `scripts/check_secrets.py` runs in CI.
