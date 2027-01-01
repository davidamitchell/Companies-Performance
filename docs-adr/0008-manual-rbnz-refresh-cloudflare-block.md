# ADR-0008: Manual RBNZ Dashboard Refresh (Cloudflare Block)

Date: 2026-12-11
Status: Accepted

## Context

The monthly `Fetch Data` workflow failed on 2026-06-01, 2026-07-01 and 2026-08-01. The RBNZ
dashboard host (`bankdashboard.rbnz.govt.nz`) answers non-browser requests with HTTP 403 and
`cf-mitigated: challenge`. A spike confirmed that a browser User-Agent does not help, and a
Playwright-driven Chromium from a datacenter environment is also refused, with the page text
"Your access to the Reserve Bank website has been restricted". The block appears to be
network-level, so GitHub-hosted runners (datacenter IPs) are expected to be refused too
(inferred, not tested on a runner). Data therefore stopped at 2025-Q4 until a manual upload
on 2026-12-10 (PR #41).

## Options considered

1. **Manual upload (chosen)** — commit the downloaded XLSX to `data/`, run `Process Data` and
   `Compute Productivity`. Releases are quarterly, so the effort is small.
2. **Playwright in the workflow** — rejected: new dependency, and the block is on IP, not on
   JavaScript capability.
3. **Ask RBNZ to allowlist** (`Servicedesk@rbnz.govt.nz`) — not ruled out, but not in our control.
4. **Self-hosted runner on a non-datacenter IP** — rejected for now: ongoing maintenance.

## Decision

Remove the monthly `schedule` trigger from `fetch-data.yml` (keep `workflow_dispatch`).
Refreshes are done by downloading the XLSX in a browser, replacing
`data/Bank-Financial-Strength-Dashboard-Data.xlsx`, then running `python scripts/process_data.py`
and `python scripts/compute_productivity.py` (or the corresponding workflows).

## Consequences

### Positive
- No more failing scheduled runs every month.

### Negative
- Data does not update unless someone uploads the file after each RBNZ quarterly release.

### Neutral
- Revisit if RBNZ allowlists us or publishes an API / alternative endpoint.
