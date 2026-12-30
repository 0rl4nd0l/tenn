# Resume Pending Downloads

`financial-engine_v2/scripts/resume_pending_downloads.py` retries PDF downloads for `documents` rows that already exist and still have an empty `pdf_sha256`. It does not discover new announcements.

Cockpit verification treats a blank `pdf_sha256` as pending and a `blocked_` marker as blocked. Resume only selects the pending rows. Headed MarketIndex recovery is the path for blocked rows.

```bash
cd financial-engine_v2
python3 scripts/resume_pending_downloads.py --ticker BHP --dry-run
python3 scripts/resume_pending_downloads.py --ticker BHP,CSL --limit-per-ticker 20
python3 scripts/resume_pending_downloads.py --ticker BHP --process-documents
```

The script inserts `backend/` on `sys.path` and does not change directory. The database is `settings.database_url` (local default `data/fe_local.db`). Resume does not create tables. A missing `documents` table exits non-zero and writes no report.

## Selection

`--ticker` can be repeated or comma-separated. Values are uppercased and de-duplicated. With no `--ticker`, the CLI uses ASX10: the first 10 symbols in `ASX20` (`BHP` through `RIO`). `WOW` is outside that default set.

For each ticker the query keeps rows whose `pdf_sha256` is `""` or SQL `NULL`, newest `published_at` first. `--limit-per-ticker N` applies to that query when `N > 0`. `0` and negative values mean no cap.

A live run then skips a later row whose `source_url` matches an earlier kept row after strip and lowercase. Dry-run counts the SQL rows and does not apply that duplicate skip. On a fixture with two BHP-style URLs that differed only by case, dry-run reported `pending_total=2` and the live run selected 1 and recorded `pending_duplicate_source_rows_skipped=1`.

Rows already marked `blocked_marketindex_headed_required` or `blocked_marketindex_403` are not pending, so resume leaves them unchanged.

## Download, retry, and MarketIndex

Each selected row calls `download_pdf_for_document`. `--max-retries` is the attempt count. Values `<= 0` become 1. The default is 4.

Only `httpx.ConnectError`, `httpx.TimeoutException`, and `httpx.NetworkError` retry. After a failed retryable attempt the script sleeps `retry_delay_seconds * attempt`. HTTP status errors, a non-PDF body, and other exceptions stop after the first attempt.

A source URL containing `marketindex.com.au` raises `marketindex_headed_required` before the GET. Resume writes `pdf_sha256=blocked_marketindex_headed_required`, increments `skipped_download`, and does not count an error. That row is then blocked, not pending. The script also has a MarketIndex HTTP 403 branch that would write `blocked_marketindex_403`, but the current downloader refuses those URLs before the request.

A successful download writes the PDF, stores the file hash, and increments `processed`. `--process-documents` then calls `process_document`. Resume does not change `ENABLE_EMBEDDINGS`, `ENABLE_QDRANT`, or `ENABLE_EXTRACTION`. Code defaults for those three are true. `scripts/run_local_backend.sh` sets them false for the API process only.

## Extraction and classification

With `--process-documents`:

- `extraction_status=failed` still increments `processed`, records `extraction_failed`, increments `extraction_failed_count`, and makes the process exit 1.
- `extraction_status=skipped` is success. That is the result when extraction is disabled.
- An exception from `process_document` is an error and does not increment `processed`. The download has already committed the hash, so a later resume will not select that row again.

Unless `--skip-importance-classification` is set, resume classifies the document ids it marked processed, including ids whose extraction failed. It does not read `ENABLE_IMPORTANCE_CLASSIFICATION`. A classification exception is stored on that ticker as `importance_classification.error` and does not increment `totals.errors`.

## Report and exits

Default report: `financial-engine_v2/reports/resume_pending_downloads_report.json`. A relative `--report` is resolved from the current working directory. Dry-run prints the plan and writes no report.

| Code | When |
| --- | --- |
| `0` | Dry-run, or every selected download either succeeded or was skipped as MarketIndex-headed, and no extraction failure was recorded |
| `1` | Any download error or any `extraction_status=failed` after the report is written |

`totals.errors` is the sum of per-ticker error records. `skipped_download` is not an error. Zero pending rows still writes a live report and exits 0.

## Callers

These scripts run resume after their own ingest unless the skip flag is set. They pass `--max-retries` from `--resume-max-retries` (default 5) and forward `--process-documents` when that flag is on. They do not pass `--skip-importance-classification`.

| Caller | Skip flag | Resume tickers |
| --- | --- | --- |
| `full_history_ticker_sync.py` | `--no-resume-pending` | the tickers from that run |
| `update_ticker_financials.py` | `--skip-resume-pending` | the one `--ticker` |
| `probe_all_system_tickers.py` | `--no-resume-pending` | the probed ticker list |

A resume exit of 1 fails those parent runs.

## Cockpit

Operations lists **Resume pending downloads**. Chat phrases include `resume pending`, `retry pending`, and `pending downloads`. The longer phrase `pending downloads and asx sweep` still routes to resume.

Cockpit defaults that differ from a bare CLI run:

- Ticker defaults to `BHP`. The CLI default with no `--ticker` is ASX10.
- `--max-retries 4` matches the CLI default. Full-history, ticker update, and probe pass 5 unless overridden.
- The report is timestamped: `reports/cockpit_resume_pending_<id>.json`.
- `--process-documents` is omitted unless `process_documents` is true. `process_documents=y` is false. Chat preview sends ticker only, so chat resume downloads without extraction.

Resume is mutating and sits in the heavy conflict group with full history, ticker financial update, rebuild, daily ingests, enrichment sweep, and headed recovery. Cockpit runs a quality gate only when the process exits 0. The gate fails when `totals.errors > 0`. A run that selects nothing, or only skips MarketIndex rows, can exit 0 and still log `Quality gate: PASS`. The gate result is logged; the stored job status stays the process status.

## Checks used for this page

Verified on a temporary SQLite database: default ASX10 dry-run, blocked and completed rows excluded, negative `--limit-per-ticker`, dry-run versus live case-insensitive source URL skip, MarketIndex headed skip, HTTP 404 with one attempt, connect-error retries for `--max-retries 3` and `0`, extraction `failed` versus `skipped`, `process_document` exception after a committed hash, classification with `ENABLE_IMPORTANCE_CLASSIFICATION=false`, missing-table dry-run failure, cockpit `build_command` defaults including `process_documents=y`, and `python3 -m unittest scripts/test_resume_pending_extraction_failures.py`.
