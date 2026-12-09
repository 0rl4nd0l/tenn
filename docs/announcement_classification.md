# Announcement Classification

With the default settings, a downloaded ASX PDF that has a real `pdf_sha256` is moved into `financial-engine_v2/data/asx/docs/<TICKER>/<announcement_type>/`. The folder name is the label. Score is a signal count used in the optional mirror filename. It does not choose the folder.

Implementation: `classify_announcement` and `classify_documents_and_materialize` in `financial-engine_v2/backend/app/services/announcement_importance.py`. Manual entrypoint: `financial-engine_v2/scripts/classify_announcement_importance.py`.

## Labels

| Priority | Folder |
| --- | --- |
| 01 | `financial_performance` |
| 02 | `operations_projects` |
| 03 | `ownership_and_holders` |
| 04 | `management_and_governance` |
| 05 | `capital_structure_securities` |
| 06 | `investor_communications` |
| 07 | `regulatory_status` |
| 08 | `other` |

Legacy folder names (`quarterly_cashflow_4c`, `financial_results`, `operations_update`, `presentation_webinar`, `substantial_holding`, `director_management`, `securities_capital_structure`, `meeting_governance`, `compliance_regulatory`, plus `high`, `medium`, `low`, `irrelevant`) are migration leftovers. A file sitting in one of those folders is eligible to be moved again.

## Decision order

Text is lowercased and trimmed before matching. Keyword checks are substring checks.

1. Structural rules win first.
   - `doc_subtype` of `4c`, `4d`, or `4e`, or a title containing `appendix 4c`, `appendix 4d`, or `appendix 4e`, becomes `financial_performance` (`subtype_or_title_financial_appendix`).
   - `doc_class` of `annual` or `half_year` becomes `financial_performance` (`class_financial_results`).
   - ASX and MarketIndex discovery store those values from `_classify` in `backend/app/providers/asx_provider.py`. A "Half Year" title is stored as class `half_year` and subtype `report`. Subtypes `4C` / `4D` / `4E` are lowercased before this check. A class value of `half-year` (hyphen) does not take this branch.
2. While the label is still `other`, title keywords are counted per type. The type with the most hits wins. An equal count keeps the earlier row in the table above.
3. While the label is still `other`, the PDF excerpt is scanned. Any of these markers promotes the row to `financial_performance`: `income statement`, `balance sheet`, `cash flow`, `operating cash`, `revenue`, `ebitda`, `earnings per share`, `net profit`.

The excerpt is the first 2 pages, capped at 12,000 characters. A missing file yields an empty excerpt. `--no-pdf-text` skips the excerpt, so step 3 cannot promote the row.

Keyword lists live in `TYPE_KEYWORDS` in the same module. Structural matches do not consult those lists. A later PDF marker does not replace a keyword label; it only adds to the score.

Score:

```text
3 * structural hits + 2 * winning keyword hits + financial-marker hits
```

The returned `financial_text_hits` list is capped at 8 names. The score uses the full marker count. With the current eight markers those two numbers match. Marker order in the list follows set iteration and is not a stable contract.

## Examples

Checked against `classify_announcement` on this tree:

| Title | Stored class / subtype | Excerpt | Label | Score | Why |
| --- | --- | --- | --- | --- | --- |
| `Appendix 4C Quarterly` | `quarterly` / `4C` | contains `revenue` | `financial_performance` | 4 | Structural hit (3) plus one marker. Title keywords are not consulted. |
| `Half Year Results` | `half_year` / `report` | empty | `financial_performance` | 3 | Class rule. |
| `Trading Halt` | `quarterly` / `other` | `revenue`, `ebitda`, `net profit` | `regulatory_status` | 5 | Keyword `trading halt` (2) plus three markers. Markers do not change the label. |
| `Results presentation` | `quarterly` / `other` | empty | `financial_performance` | 2 | `results` and `presentation` tie at one hit. `financial_performance` is earlier. |
| `Investor presentation results` | `quarterly` / `other` | empty | `investor_communications` | 4 | `presentation` and `investor presentation` beat `results`. |
| `CEO presentation` | `quarterly` / `other` | empty | `management_and_governance` | 2 | `ceo` and `presentation` tie. Management is earlier. |
| `AGM trading halt` | `quarterly` / `other` | empty | `management_and_governance` | 2 | `agm` and `trading halt` tie. Management is earlier. |
| `Appendix 3Y` | `quarterly` / `other` | empty | `capital_structure_securities` | 2 | Keyword `appendix 3y`. |
| `Appendix 3Y Change of Director's Interest Notice` | `quarterly` / `other` | empty | `management_and_governance` | 2 | `appendix 3y` and `change of director` tie. Management is earlier. |
| `Change in substantial holding` | `quarterly` / `other` | empty | `ownership_and_holders` | 4 | Both `substantial holding` and `change in substantial holding` match. |
| `Drilling update` | `quarterly` / `other` | contains `revenue` and `ebitda` | `operations_projects` | 4 | Keyword wins. Markers add 2 and leave the label. |
| `Executive summary of drilling` | `quarterly` / `other` | empty | `management_and_governance` | 2 | `executive` matches. `drilling` alone is not the `drilling update` keyword. |
| `Press conference` | `quarterly` / `other` | empty | `investor_communications` | 2 | Substring `conference`. |
| `ASX Release` | `quarterly` / `other` | empty | `regulatory_status` | 2 | Substring `asx release`. |
| `Site visit notes` | `quarterly` / `other` | `income statement`, `revenue`, `net profit` | `financial_performance` | 3 | No title keyword, so markers promote it. |
| `Site visit notes` | `quarterly` / `other` | empty | `other` | 0 | No structural hit, keyword, or marker. |
| `Trading Halt Appendix 4C` | `quarterly` / `other` | empty | `financial_performance` | 3 | Title contains `appendix 4c`, so the trading-halt keyword is ignored. |

## Which rows are sorted

A row is skipped when the PDF path is missing, `pdf_sha256` is empty, or `pdf_sha256` starts with `blocked_`. Pending downloads stay unsorted until a later run sees a real file and a real hash. Blocked MarketIndex markers (`blocked_marketindex_403`, `blocked_marketindex_headed_required`, `blocked_marketindex_no_candidate`, `blocked_marketindex_headed_error`) stay unsorted.

`--only-unsorted` also skips a file whose resolved path is under `data/asx/docs/<TICKER>/<current type>/...`. That root is a path relative to the process working directory, resolved at runtime. It is independent of `DOCS_ROOT`. Legacy folder names are still sorted. A path outside that tree is still sorted; the relative-path check swallows the error and continues.

`--limit N` keeps the N newest `published_at` values (`NULL` last) after the ticker and id filters. `0` means no limit. With several `--ticker` values the limit applies once per ticker.

Passing document ids keeps only values that parse as UUIDs. When every id is invalid, the call returns `classified_count: 0`, `skipped_count: 0`, and `error: "no valid UUID document_ids supplied"`. The CLI does not take document ids.

## File move

`IMPORTANCE_SORT_SOURCE_DOCS` defaults to true. The PDF moves to `<ticker root>/<label>/<original filename>`.

The ticker root is the PDF's parent. When that parent directory is a current type, a legacy type, or `high` / `medium` / `low` / `irrelevant`, the ticker root is the grandparent. A name collision writes `<stem>__<n><suffix>`.

Each successful move updates `documents.pdf_path` and commits. If that commit fails, the code tries to rename the file back and then omits the row from both `classified_count` and `skipped_count`. If the rename itself raises, the database session is rolled back and the row is still recorded against the original path.

When `ticker` is set, empty legacy directories under the working-directory path `data/asx/docs/<TICKER>` are removed with `rmdir`. Current type directories are left in place. A call that omits `ticker` (all tickers, or a batch of document ids) does not prune.

## Optional importance mirror

`IMPORTANCE_MATERIALIZE_OUTPUT` defaults to false. Ingestion and the CLI follow that setting. The Python function itself defaults `materialize_output` to true when a caller omits the argument.

With the mirror on, each classified PDF also produces a file at:

```text
data/asx/importance/<TICKER>/<label>/<priority>_s<score>_<date>_<slug>_<document_id>.pdf
```

- Priority is the table index above, `01` through `08`.
- Score is clamped to `-99..99` and printed with a sign, for example `01_s+04` or `07_s-03`.
- Date is `YYYY-MM-DD` when `published_at` is a `datetime`, otherwise `undated`.
- The slug is the title lowercased, non-alphanumeric runs collapsed to one dash, truncated to 96 characters. An empty slug becomes `announcement`.

`IMPORTANCE_LINK_MODE` defaults to `symlink`. A symlink that raises `OSError` is replaced by a copy (`copy_fallback`). Any other mode copies (`copy`). The CLI accepts only `symlink` and `copy`.

One mirror file is kept per document id inside a label directory. A later run that assigns a different label leaves the previous label's file where it is.

When `ticker` is set and the mirror is on, legacy directories under `data/asx/importance/<TICKER>` are deleted with `rmtree`, including directories that still contain files. The source tree only drops empty legacy directories.

`scripts/cleanup_legacy_importance_mirror.py` removes the whole mirror tree. Without `--yes` it prints file and byte counts and exits. The default target is `financial-engine_v2/data/asx/importance`.

## Where classification runs

| Caller | Rows | Ticker argument |
| --- | --- | --- |
| `backfill_ticker_sync` in `pipeline.py`, and `run_pipeline_sync` in `pipeline_service.py` | `new_document_ids` from that discovery | the backfill ticker, so empty legacy source dirs can be pruned |
| `scripts/full_history_ticker_sync.py` | through `backfill_ticker_sync`; the log field is `importance_classified` | per ticker |
| `POST /api/backfill/...` when `TASK_MODE=sync` | the sync pipeline above | per ticker |
| `app.worker_tasks.backfill_ticker` | `run_pipeline_sync` | per ticker |
| `scripts/daily_asx_all_announcements_action.py` | new ids for that day | omitted, so legacy prune does not run |
| `scripts/daily_asx_marketwide_action.py` | new ids for that day | omitted |
| `scripts/asx_enrichment_sweep_action.py` | new ids; with `--download-existing-missing`, also existing rows it selected because the file was missing, the hash was empty, or the hash started with `blocked_` | omitted |
| `scripts/resume_pending_downloads.py` | ids downloaded in that run, unless `--skip-importance-classification` | per ticker |
| `scripts/recover_marketindex_headed.py` | ids whose outcome is `downloaded`; dry-run skips this call | omitted |
| Compose worker `worker/worker_app/tasks.py` (`celery -A worker_app.celery_app:celery`) | none | the task downloads and can process documents, and folder sorting waits for a later sync or CLI run |

`ENABLE_IMPORTANCE_CLASSIFICATION` defaults to true. Set it to `false` to skip the call. A raised error inside a caller is stored as `{"error": "<message>"}` in place of the classification result. Rows that already committed a path update stay moved.

Opening the PDF for the excerpt is outside the per-row skip handler. One unreadable PDF aborts the rest of that call.

## CLI

Run from `financial-engine_v2/` so `data/asx/docs` is the engine data directory:

```bash
python3 scripts/classify_announcement_importance.py --dry-run --ticker BHP
python3 scripts/classify_announcement_importance.py --ticker BHP
python3 scripts/classify_announcement_importance.py --ticker BHP,RIO --limit 500 --only-unsorted
python3 scripts/classify_announcement_importance.py --ticker BHP --no-pdf-text --no-sort-source-docs --materialize-output
```

`--dry-run` prints the plan and skips the database, PDF reads, file moves, and the report write.

The report default is `financial-engine_v2/reports/importance/announcement_importance_report.json`. It includes per-ticker `classified_count`, `skipped_count`, `by_type`, and the item list (`label`, `score`, `signals`, `pdf_path`, `target_path`).

`--materialize-output` is a store-true flag. It turns the mirror on for that process. When `IMPORTANCE_MATERIALIZE_OUTPUT` is already true, this CLI has no flag that turns the mirror off.

## Settings

Pydantic settings in `backend/app/core/config.py`. Environment names are the uppercase field names.

| Setting | Default | Effect |
| --- | --- | --- |
| `ENABLE_IMPORTANCE_CLASSIFICATION` | `true` | Callers skip classification when false. |
| `IMPORTANCE_SORT_SOURCE_DOCS` | `true` | Move the source PDF into the type folder and update `pdf_path`. |
| `IMPORTANCE_INCLUDE_PDF_TEXT` | `true` | Read the 2-page excerpt. The CLI flag `--no-pdf-text` forces this off. |
| `IMPORTANCE_MATERIALIZE_OUTPUT` | `false` | Also write the importance mirror. |
| `IMPORTANCE_LINK_MODE` | `symlink` | Mirror method. CLI choices: `symlink`, `copy`. |
| `IMPORTANCE_OUTPUT_ROOT` | `financial-engine_v2/data/asx/importance` | Mirror root passed by callers. The function's own default, if a caller omits it, is the relative path `data/asx/importance`. |

## Pitfalls

- Substring keywords are broad. `ceo`, `agm`, `results`, `presentation`, `conference`, `executive`, and `asx release` fire inside longer titles.
- Equal keyword counts keep the earlier label. `Results presentation` is `financial_performance`. `Appendix 3Y` plus "change of director" is `management_and_governance`.
- Financial markers on page 3 or later never promote a row. Markers also never override a keyword or structural label.
- Backfill and the daily scripts classify newly inserted ids. Documents already in the database stay where they are until the manual CLI, resume, headed recovery, or a sweep with `--download-existing-missing`.
- Run `--only-unsorted` from `financial-engine_v2/`. From the repository root, `data/asx/docs/<TICKER>` does not match the engine tree, the relative check fails open, and already-sorted files are classified again. Legacy pruning uses that same relative path and does nothing when the directory is absent.
- A failed `pdf_path` commit drops the row out of both counts after attempting to move the file back.
- The mirror does not delete the previous label's file when a document changes type.
