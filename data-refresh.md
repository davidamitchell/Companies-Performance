# Data refresh runbook

How to update every data input to the dashboard. **Audience:** the maintainer (or an agent) refreshing data after a new release.

Why this is manual: `bankdashboard.rbnz.govt.nz` and `www.rbnz.govt.nz` return HTTP 403 (Cloudflare challenge / "access restricted") to non-residential IPs, including GitHub runners and headless browsers. Several bank sites block cloud IPs too. See [ADR-0008](docs-adr/0008-manual-rbnz-refresh-cloudflare-block.md). Downloading in your own browser is the only reliable route.

## Prerequisites

```bash
python -m venv .venv && .venv/bin/pip install -e ".[dev]"
git checkout -b data/<source>-<yyyy-mm-dd>   # never commit to main
```

All commands below run from the repo root. Finish every refresh with `make check && make test`, append to `PROGRESS.md`, and open a PR. Do not hand-edit anything under `data/processed/` or `docs/data/`; regenerate it.

## Schedule

| Source | Released | Refresh |
|---|---|---|
| RBNZ Bank Dashboard | Quarterly, shortly after banks' disclosure dates | Each quarter |
| RBNZ B2 OCR | Monthly (OCR decisions ~7 per year) | With each dashboard refresh |
| Employee / customer reference | Annually (bank annual reports, KPMG FIPS) | Once a year |
| Disclosure PDFs | Half-yearly (Mar and Sep year-ends for ANZ; check each bank) | Each half |

## 1. RBNZ Bank Financial Strength Dashboard (core metrics)

Feeds `data/processed/metrics.csv`, `docs/data/processed/metrics.json`, and (with reference data) productivity.

1. Open <https://bankdashboard.rbnz.govt.nz/> in a browser and download the data file (direct link: `https://bankdashboard.rbnz.govt.nz/datafiles/Bank-Financial-Strength-Dashboard-Data.xlsx`). The browser may save it with a date suffix, e.g. `...-10-12-2026.xlsx`.
2. Save it over `data/Bank-Financial-Strength-Dashboard-Data.xlsx` (exact name; this is `committed_file` in `config/sources.yaml`).
3. Regenerate:
   ```bash
   .venv/bin/python scripts/process_data.py
   .venv/bin/python scripts/compute_productivity.py
   ```
4. Check the log line `Parsed N rows (M missing values ...)`. About 70 missing values per quarter is normal (overseas parent groups have 10 blank metrics each). A large jump means the XLSX layout changed; see [ADR-0004](docs-adr/0004-rbnz-data-contract.md).
5. Confirm the newest period: `cut -d, -f5 data/processed/metrics.csv | sort -u | tail -2`.

## 2. RBNZ B2 Official Cash Rate (macro overlay)

Feeds `data/processed/ocr.csv` and `docs/data/processed/ocr.json`, which drive the OCR line and rate-change annotations on the site. Until this is loaded those features render nothing.

1. Open <https://www.rbnz.govt.nz/statistics/series/data-file-index-page>, find **B2 Wholesale interest rates**, and download **Monthly close** (`hb2-monthly-close.xlsx`).
2. Save as `data/rbnz-ocr.xlsx` (the `committed_file` in `config/sources.yaml`; `data/raw/*.xlsx` is git-ignored).
3. Regenerate: `.venv/bin/python scripts/process_ocr.py` (writes `data/processed/ocr.csv` and `docs/data/processed/ocr.json`).
4. The parser has only been tested against mocked workbooks. On the first real upload, confirm the log shows the expected OCR column and a latest quarter that matches the RBNZ site.

Other public sources (**unverified**, not yet evaluated; tracked as BACKLOG W-0104):

- [eolas.nz](https://docs.eolas.nz/sources/rbnz/) republishes RBNZ B2 (`rbnz_b2_wholesale_rates_monthly`). It is a third-party mirror; check licence, signup and accuracy before relying on it.
- BIS and OECD publish central-bank policy rates. They could not be reached from this environment, so coverage and URLs are unchecked.

Any alternative must reproduce the RBNZ values exactly (no imputation; see AGENTS.md Financial Accuracy).

## 3. Employee and customer reference data (productivity metrics)

Feeds Profit, Gross Income and Expenses per Employee and per Customer. There is no public machine-readable feed; values are transcribed from reports. Latest data point is currently **2024-12-31**, so 2025+ quarters reuse end-2024 headcount and customers.

Edit the CSVs (append rows; keep sorted by `period_end`):

- `data/reference/employees.csv`: `bank_id,period_end,fte,source,confidence`
- `data/reference/customers.csv`: `bank_id,period_end,active_customers,unique_customers,estimation_method,confidence`

Where to look:

| Need | Source |
|---|---|
| FTE | Each bank's annual report or General Disclosure Statement (staff numbers); KPMG *Financial Institutions Performance Survey* (FIPS) |
| Customers | Bank annual reports and investor presentations; NZ Banking Association retail banking insights; otherwise a documented estimate |

Set `confidence` to `exact` (stated in an official document), `triangulated` (cross-checked from two sources) or `estimated`. Record the document name and year in `source`/`estimation_method`. Then run `scripts/compute_productivity.py`. Bank IDs must match `entity` names in `metrics.csv` (ANZ, ASB, BNZ, Kiwibank, Rabobank, Westpac).

## 4. Bank disclosure PDFs (General Disclosure Statements)

Feeds `data/processed/disclosures.csv`, `docs/data/processed/disclosure_metrics.json` and the Disclosures page.

Automated first (works for banks whose CDN allows runners):

```bash
.venv/bin/python scripts/download_disclosures.py --batch --bank anz
```

If a bank is `not_reachable` in `config/sources.yaml` (currently Kiwibank and most Rabobank periods; Westpac has no PDFs yet):

1. Download the PDF in a browser from the bank's investor/disclosure page (`investor_relations_url` in `config/sources.yaml`).
2. Save as `data/raw/financial_disclosures/<bank_id>/<bank_id>-disclosure-<period_end>.pdf`, e.g. `anz-disclosure-2026-03-31.pdf`.
3. Add the report (`period_end`, `period_type`, `url`, `status`) to the bank's `reports` list in `config/sources.yaml`.
4. Generate the sidecar: `.venv/bin/python scripts/download_disclosures.py --backfill-metadata --bank <bank_id>`.
5. Rebuild: `.venv/bin/python scripts/build_disclosures_index.py && .venv/bin/python scripts/process_disclosures.py`.

Image-based PDFs (for example Rabobank's balance sheet) yield null values with a warning; do not guess them.

## After any refresh

1. `make check && make test`
2. `git diff --stat` should touch only the inputs you changed and their derived outputs.
3. Append a dated entry to `PROGRESS.md`; add a `CHANGELOG.md` entry only for schema or pipeline changes.
4. Open a PR. Merging to `main` redeploys GitHub Pages when `docs/**` or `data/processed/**` changed.

## Workflows

| Workflow | Use |
|---|---|
| Fetch Data | Manual only, and currently blocked by the RBNZ 403. Do not use. |
| Process Uploads | Runs automatically when the dashboard XLSX, `data/rbnz-ocr.xlsx` or `data/reference/**` changes on `main`; regenerates metrics, productivity and OCR and commits them as the bot. Because a PR already includes regenerated outputs when you run the scripts locally, this is a safety net for web-UI uploads. |
| Process Data / Compute Productivity | Manual dispatch re-runs one step and commits straight to `main`. |
| Download Disclosures | Manual dispatch for banks whose CDN allows runners. |
