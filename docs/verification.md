# Verification log

A dated record of what was actually checked, newest first. Write what ran and what it showed,
not what should work. Keep the "Still needs a hosted check" list honest.

## Still needs a hosted check

- First staging deploy: `mise run release staging`, then `curl -fsS https://<host>/healthz`
- A signed-out request to the web host redirects to Cloudflare Access
- The OpenTofu checks workflow (`.github/workflows/infra.yml`) on GitHub: its last run (10 Nov 2026, PR #1) failed within seconds before any step ran, and it has not run since (it runs only on PRs that touch `infra/**`, `mise.toml` or the workflow, or by hand). Re-run it with workflow_dispatch and confirm it passes

## Log

### 2026-12-04: OpenTofu checks, locally

- `mise run infra:check`: pass (all five tofu test suites, 0 failed)
- Not checked: the same checks on GitHub (see above)

<!--
### YYYY-MM-DD: <what changed>
- `mise run verify`: pass
- `mise run test:e2e`: 8 passed (desktop, phone)
- Not checked: <anything skipped, and why>
-->
