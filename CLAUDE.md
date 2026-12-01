# CLAUDE.md — Unison fork of google-ads-mcp

This repo is Unison's fork of [`googleads/google-ads-mcp`](https://github.com/googleads/google-ads-mcp).
It is a Python project (not Next.js), so the global Unison stack defaults do
not apply here. We deploy it to Google Cloud Run as a remote MCP server that
Unison staff use through a claude.ai custom connector.

The source of truth for infrastructure (GCP project, Cloud Run service,
secrets, Firestore, OAuth clients, deploy commands) is Jort's Obsidian note
`AI/Advertising met AI/02 — Google Ads MCP.md`. Do not duplicate secrets or
infra details into this repo.

## Remotes

- `origin` = `jort-cmd/google-ads-mcp` (our fork; PRs go here)
- `upstream` = `googleads/google-ads-mcp`

`gh` defaults to the upstream repo for some commands. Always pass
`--repo jort-cmd/google-ads-mcp`.

## Our divergence from upstream

Keep this list minimal. Every change here becomes a merge burden.

1. `Dockerfile`: installs `".[firestore]"` so `GOOGLE_ADS_MCP_STORAGE_TYPE=firestore`
   can persist OAuth client registrations and tokens across Cloud Run cold
   starts. Without it, users have to re-authenticate after every scale-to-zero.
2. `CLAUDE.md` (this file).

We pinned `fastmcp<4` until 2026-12. That pin is gone: upstream now requires
`fastmcp>=4.2.5`, and its Dockerfile asserts a 4.x install. Don't reintroduce it.

## Syncing with upstream

```bash
git fetch upstream
git switch -c chore/sync-upstream-<date>
git merge upstream/main
# Fix the Dockerfile if the merge mangled the [firestore] extra
# Run the tests (below), then push and open a PR against origin/main
```

## Tests

Python >= 3.11. Install into a throwaway venv (never into the repo):

```bash
pip install ".[firestore]" pytest
python -m pytest -q --ignore=tests/smoke/test_token_usage.py
```

`tests/smoke/test_token_usage.py` needs `google-genai` and a Gemini key, so it
is skipped locally. `noxfile.py` has the upstream lint/test sessions.

## Gotchas

- **Write tools are on by default** since upstream v0.0.6: `labels` and
  `assets` namespaces in `ads_mcp/tools_config.yaml`, protected only by a
  propose-and-confirm flow. Override with `GOOGLE_ADS_MCP_TOOLS_CONFIG`
  pointing at a different YAML file if the connector should stay read-only.
- Tool names are namespaced (`search_search`, `customers_list_accessible_customers`, ...).
  When tools are added or renamed, per-tool permissions in the claude.ai connector
  need resetting.
- Never deploy without explicit go-ahead. Jort usually runs `gcloud builds submit` /
  `gcloud run services update` himself. Auto mode tends to block those commands.
