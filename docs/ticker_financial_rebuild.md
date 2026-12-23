# Ticker Financial Rebuild and Audit

These commands re-extract financial rows from PDFs already on disk, then check the stored `asx_periodic_financials` rows. They do not download announcements.

| Command | Role |
| --- | --- |
| `financial-engine_v2/scripts/rebuild_ticker_financials_from_docs.py` | Re-run `process_document` for one ticker |
| `financial-engine_v2/scripts/rebuild_ticker_dataset.py` | Thin wrapper around that rebuild CLI |
| `financial-engine_v2/scripts/audit_ticker_financials.py` | Read-only quality check of stored rows |

Run them from `financial-engine_v2/`. Each script inserts `backend/` itself. The database is `settings.database_url` (local default `data/fe_local.db`). Cockpit runs the same scripts with cwd `financial-engine_v2`.

```bash
cd financial-engine_v2
python3 scripts/rebuild_ticker_financials_from_docs.py --ticker BHP --dry-run
ENABLE_EXTRACTION=true python3 scripts/rebuild_ticker_financials_from_docs.py --ticker BHP
python3 scripts/audit_ticker_financials.py --ticker BHP
```

`ENABLE_EXTRACTION` is not changed by the rebuild CLI. Code default is true. `scripts/run_local_backend.sh` sets it false for the API process only. A rebuild started with extraction disabled still opens each PDF, writes an `extraction_runs` row with status `skipped`, increments `processed_count`, and leaves financial rows unchanged. Exit code stays 0 when every selected PDF opens.

## Rebuild selection

The CLI loads every `documents` row for the uppercased ticker, newest `published_at` first, then applies filters in this order:

1. `--since` keeps rows whose `published_at` is present and `>=` the parsed cutoff.
2. Unless `--include-non-financial-candidates` is set, keep financial-like candidates only.
3. `--limit N` keeps the first N remaining rows. `0` means no cap. A negative limit exits 1.

A candidate matches when `doc_subtype` is `4c`, `4d`, `4e`, `report`, or `activities` (case-insensitive), or when the title contains one of: `appendix 4c`, `appendix 4d`, `appendix 4e`, `quarterly`, `half year`, `half-year`, `annual report`, `financial report`, `results`, `cash flow`, `cashflow`, `activities report`, `production report`. `doc_class` is ignored. `Investor presentation` is not a candidate. `Results presentation` is, because the title contains `results`.

Empty `pdf_sha256` values are still selected. The rebuild does not download a missing file.

Without `--force`, a document that already has any `extraction_runs` row with status `ok` is recorded as `skipped_already_extracted` and is not processed. The check is any prior `ok` row, not only the latest run. A document with no `ok` run is processed again, including when later runs failed or were skipped.

`--force` reprocesses those rows. `--with-embeddings` leaves embedding and Qdrant settings alone. Without that flag, the process sets both off for the run.

### `--since` on local SQLite

`--since` is parsed with `datetime.fromisoformat`. A naive value is treated as UTC. A blank or unparsable value is ignored, and the run continues with no date filter.

On the local SQLite database, stored `published_at` values come back timezone-naive. Dry-run applies `--since` in SQL and can print `docs_since_count`. A live run compares those naive timestamps with the aware cutoff and raises `TypeError: can't compare offset-naive and offset-aware datetimes` before writing a report. Dry-run `docs_since_count` counts every ticker document on or after the cutoff. It does not apply the financial-candidate filter, the skip-already-extracted rule, or `--limit`.

### Rebuild exits and report

Default report: `financial-engine_v2/reports/rebuild_ticker_financials_from_docs_report.json`. Dry-run prints the plan and writes no report.

| Code | When |
| --- | --- |
| `0` | Dry-run, or every selected document was skipped or returned without an exception and without `extraction_status=failed` |
| `1` | Blank ticker, negative `--limit`, any `extraction_status=failed`, or any exception from `process_document` (missing PDF, for example) |
| `2` | `--ticker` omitted |

Report `status` is `success` only when `error_count` is 0. Otherwise it is `partial_failure` and the process exits 1. `processed_count` includes extraction `skipped` and `failed` results. `skipped_count` counts only `skipped_already_extracted`.

`process_document` writes `asx_periodic_financials` only when extraction status is `ok` and the model JSON has `period_type` in `Q|H|A` plus a parsable `period_end`. A successful rebuild can still add zero financial rows.

## Wrapper

`rebuild_ticker_dataset.py` forwards `--ticker`, `--limit`, `--since`, `--force`, `--with-embeddings`, `--dry-run`, and `--report`. It always passes `--limit`, including `0`. It has no `--include-non-financial-candidates` flag. Its exit code is the rebuild CLI exit code.

## Audit

The audit reads `asx_periodic_financials` for one ticker. It does not call the extractor.

Default threshold is `0.40`. A row is low confidence only when `confidence_metrics` is present and strictly below the threshold. `0.40` itself is not flagged. A null confidence is not flagged. Thresholds outside `[0, 1]` exit 1.

Period gaps are checked only for `Q`, `H`, and `A`, using consecutive `period_end` values of the same type:

| Type | Expected gap | Tolerance | Flags when gap days are greater than |
| --- | --- | --- | --- |
| `Q` | 92 | 45 | 137 |
| `H` | 183 | 70 | 253 |
| `A` | 365 | 120 | 485 |

Other `period_type` values are counted in `rows_by_period_type` and skipped by the gap check.

A missing source document means `source_document_id` is absent from `documents`. A missing PDF is checked only when that document row exists. A relative `pdf_path` is resolved against `financial-engine_v2/`.

Issue lists keep at most 50 low-confidence rows, 50 missing-source rows, 50 missing PDFs, and 100 gap issues. Counts are untruncated.

Default report: `financial-engine_v2/reports/audit_ticker_financials_report.json`.

| Result | Exit |
| --- | --- |
| No rows, or no issues | `status=ok`, exit 0 |
| Any low-confidence row, missing source, missing PDF, or gap | `status=warn`, exit 1 |
| Blank ticker or threshold out of range | exit 1, no report |
| `--ticker` omitted | exit 2 |

Zero stored rows is `ok`. The audit does not treat an empty ticker as a warning.

## Cockpit

Updater buttons **Rebuild Financials From Docs** and **Audit Financials QA** call `rebuild_ticker_financials` and `audit_ticker_financials`. Chat phrases include `rebuild financials` and `audit financials`.

Cockpit defaults that differ from the CLI:

- Rebuild passes `--limit 50` unless the caller sets `limit` to `0` or another positive value. The CLI default with no `--limit` is all selected documents.
- Rebuild and audit reports are timestamped: `reports/rebuild_ticker_financials_from_docs_<TICKER>_<id>.json` and `reports/audit_ticker_financials_<TICKER>_<id>.json`.
- Audit always passes `--low-confidence-threshold`, default `0.4`.
- Rebuild does not pass `--with-embeddings` or `--force` unless those args are supplied. The Updater rebuild button sends ticker and optional `since` only.

Rebuild is mutating and sits in the heavy conflict group with full history, ticker financial update, daily ingests, resume, and headed recovery. Audit is not mutating, so it does not join that group. Cockpit runs a quality gate only for a mutating action that exits 0. The rebuild gate fails when `selected_count` is 0 or `processed_count` is 0, so a run that skips every already-extracted document can exit 0 and still log `Quality gate: FAIL`. The gate result is logged; the stored job status stays the process status. Audit never enters that gate. A warn result exits 1 and marks the job failed. The audit report stores `counts.low_confidence_rows` and `status=warn`, which do not match the unused gate fields `low_confidence_count` and `settings.max_low_confidence`.

`update_ticker_financials.py --zero-rows-policy auto_rebuild_fail` invokes the rebuild CLI with `--limit 120 --force` when the post-update row count is still 0.

## Checks used for this page

Verified on a temporary SQLite database: candidate title and subtype cases, gap boundaries 137/138, 253/254, and 485/486, dry-run versus live `--since`, extraction disabled versus a failed extraction, empty `pdf_sha256` selection, audit warn exits, and cockpit `build_command` defaults including rebuild `--limit 50`.
