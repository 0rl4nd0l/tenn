# Cockpit Action Runner

The cockpit action registry is the operator catalog for ingestion jobs. Chat commands, chat buttons, and the Operations screen all call `CockpitApp.execute_action`, which builds a command from `ActionRegistry` and runs it as a subprocess.

Implementation:

- Catalog and defaults: `financial-engine_v2/cockpit/core/actions.py`
- Run, confirm, and quality-gate logging: `financial-engine_v2/cockpit/ui/app.py` (`execute_action`)
- Button argument sources: `financial-engine_v2/cockpit/ui/screens.py`
- Phrase routing: `ChatController.detect_action_intent` in `financial-engine_v2/cockpit/core/chat.py`
- Conflict window and report gates: `financial-engine_v2/cockpit/core/action_runtime_guards.py`

Jobs run with working directory `financial-engine_v2` (the cockpit `repo_root`). Stdout and stderr go to `reports/cockpit/logs/<job_id>.out.log` and `.err.log`. The interpreter is `financial-engine_v2/.venv/bin/python` when that file exists, otherwise the parent repo `.venv`, otherwise the interpreter that started the TUI.

`config/cockpit.yaml` sets `actions.confirm_required: true`. That flag applies to every catalog entry, including the read-only audit.

## Catalog

Empty-argument commands below are what `build_command(action_id, {})` produces. Report paths include a random 8-hex suffix and are omitted. Sweep and chunked commands also pass pacing defaults `request_delay_ms=700`, `request_jitter_ms=900`, `failure_backoff_ms=2500`, and `max_consecutive_failures=50`.

| Action id | Script | Timeout | Empty-args command shape |
|---|---|---:|---|
| `full_history` | `scripts/full_history_ticker_sync.py` | 7200s | `--ticker BHP --years 5` |
| `update_ticker_financials` | `scripts/update_ticker_financials.py` | 7200s | `--ticker BHP --years 5 --process-documents` |
| `rebuild_ticker_financials` | `scripts/rebuild_ticker_financials_from_docs.py` | 7200s | `--ticker BHP --limit 50` |
| `audit_ticker_financials` | `scripts/audit_ticker_financials.py` | 1800s | `--ticker BHP` (read-only) |
| `daily_marketindex` | `scripts/daily_marketindex_action.py` | 3600s | `--download-limit 0`, min count 5, success ratio 0.35, null-retry delay 15s |
| `daily_asx_marketwide` | `scripts/daily_asx_all_announcements_action.py` | 7200s | `--date` is the local calendar day |
| `asx_enrichment_sweep` | `scripts/asx_enrichment_sweep_action.py` | 14400s | `--end-date` local day, `--days-back 30`, `--download-existing-missing` |
| `probe_all_system_tickers` | `scripts/probe_all_system_tickers.py` | 14400s | `--years 5 --max-tickers 0 --ticker BHP` |
| `asx_enrichment_chunked` | `scripts/run_asx_enrichment_chunked.py` | 14400s | `--total-days-back 1825`, `--download-existing-missing` |
| sort action | `scripts/classify_announcement_importance.py` | 7200s | `--only-unsorted`, no `--ticker` |
| `resume_pending` | `scripts/resume_pending_downloads.py` | 3600s | `--ticker BHP` |
| `recover_headed` | `scripts/recover_marketindex_headed.py` | 7200s | `--ticker BHP --limit 50` |

`download-limit 0` makes `daily_marketindex_action.py` omit the inner download `--limit`. `marketindex_download_pdfs.py` treats `--limit 0` as no cap. The min-count and min-ratio flags are still passed.

`probe_all_system_tickers.py` treats `--max-tickers 0` as every remaining ticker. An explicit `--ticker` keeps only that symbol, including a symbol that is absent from `documents`. Omitting `--ticker` loads distinct `documents.ticker` values.

The sort action id is `sort_`, then `asx`, then `_docs`, with nothing between those pieces. `/actions list` prints it beside `classify_announcement_importance.py`. That script treats a missing `--ticker` as one pass with `ticker=None` (logged as `ALL`). `--limit` defaults to 0, which the script treats as no document cap. The registry adds `--only-unsorted`, so already-sorted files stay put.

Dates use `datetime.now()` in the local timezone, formatted `%Y-%m-%d`.

## How a run starts

| Launch | Arguments |
|---|---|
| Chat `/run <action_id> key=value` | `key=value` tokens. Tokens without `=` are ignored. Shell quoting works (`shlex.split`). |
| Chat buttons (Daily, Sweep, Probe, Chunked, Sort) | Empty argument string. The chat input is ignored. |
| Operations shortcuts and Preview + Run | The Operations args box. Its initial value is `ticker=BHP years=5`. |
| Updater "Run Financial Refresh + Snapshot" | Ticker, years, and process flag from the Updater fields. Default years `5`, process text `true`. |
| Plain-language action phrase | A staged preview. The job starts after `/confirm`. |

`/actions` and `/actions list` print id, label, and `mutating` or `read-only`.

One job can run in the process. A second start logs `Action already running` and returns. Kill Running Action sends terminate, waits 5 seconds, then kill. A timeout sets job status `failed` and exit code `124`. Status `success` means exit code 0.

`--read-only` refuses a mutating action. A dry-run of that same action is still allowed.

## Confirmation and dry-run

The confirm modal waits up to 3600 seconds. A timeout is a cancel.

These keys are removed before the script command is built: `dry_run`, `dry-run`, `dryrun`, `preview_only`, `preview-only`, `noop`, `no-op`. Any one of `1`, `true`, `yes`, `on`, `y`, `ok` turns dry-run on. `preview-only=false` together with `dry_run=true` stays on, because the flags are OR-ed.

Dry-run skips the confirm modal.

- Mutating actions append `--dry-run` when the command does not already contain it, then execute that command.
- `audit_ticker_financials` prints the command and does not execute it.

Script booleans use a smaller true set: `1`, `true`, `yes`, `on`. `process_documents=y` is false. For `update_ticker_financials`, false appends `--no-process-documents` and leaves `--process-documents` off. `process_documents=yes` does the opposite.

## Phrase routing

A phrase match returns a preview and skips the LLM. `/confirm`, or a pending reply of exactly `yes`, `y`, `ok`, or `okay`, runs it with confirmation already satisfied. `/cancel`, or exactly `no`, `n`, or `cancel`, drops it. `yes please` stays a normal chat message.

The announcement pattern runs first. If the text has `update`, `refresh`, `sync`, `download`, or `pull`, and also `announcement(s)`, `news`, `doc(s)`, or `document(s)`, the action is `update_ticker_financials`. `download the docs` and `please download announcements` take this path.

Otherwise the longest keyword wins:

| Action id | Keywords |
|---|---|
| `full_history` | `backfill`, `full history`, `history sync` |
| `update_ticker_financials` | `update ticker`, `refresh ticker`, `refresh financials`, `update financial data` |
| `rebuild_ticker_financials` | `rebuild financials`, `rebuild ticker financials`, `reprocess docs financials` |
| `audit_ticker_financials` | `audit financials`, `financial qa`, `check financial quality` |
| `daily_marketindex` | `daily marketindex`, `daily ingest`, `marketindex today` |
| `daily_asx_marketwide` | `daily asx`, `asx daily all`, `asx all announcements`, `all asx announcements today` |
| `asx_enrichment_sweep` | `asx enrichment`, `bulk asx ingest`, `ingest as many asx announcements`, `asx sweep` |
| `probe_all_system_tickers` | `probe all system tickers`, `all system tickers`, `all docs tickers`, `5 year all tickers` |
| `asx_enrichment_chunked` | `asx enrichment chunked`, `chunked enrichment`, `5 year asx enrichment` |
| sort action | `sort asx docs`, `classify announcements`, `sort announcements`, `organise asx docs` |
| `resume_pending` | `resume pending`, `retry pending`, `pending downloads` |
| `recover_headed` | `recover headed`, `headed recovery`, `recover marketindex` |

`pending downloads and asx sweep` is `resume_pending` (`pending downloads` is longer than `asx sweep`). `recover marketindex today` is `recover_headed`. `run asx enrichment chunked for 5 years` is `asx_enrichment_chunked`. The words `5 years` do not change `--total-days-back`; the registry default stays 1825.

Preview arguments are only `ticker`, plus `years=1` and `process_documents=true` when the action is `update_ticker_financials`. Every other flag stays at the empty-args default. `update financial data for CSL` therefore runs `--ticker CSL --years 1 --process-documents`. A `/run update_ticker_financials ticker=CSL` with no years uses `--years 5`.

Ticker detection uses the same chat rules as analysis. The preview then fills a missing ticker with `BHP`. Consequences checked against `build_chat_response`:

- `sort asx docs`, `organise asx docs`, and `sort asx docs for CSL` all detect ticker `DOCS`, because `asx` plus the next 2–5 letter word is read as a symbol. The command is `--ticker DOCS --only-unsorted`.
- `sort announcements` detects ticker `SORT`.
- `classify announcements` detects no ticker, so the preview uses `BHP`.
- `asx sweep` detects ticker `SWEEP`. The sweep command has no `--ticker` flag; `--end-date` is still the local day. The chat screen stores `SWEEP` as the last detected ticker.
- `probe all system tickers` with no prior ticker previews `--ticker BHP --years 5`. With prior ticker `CSL`, the same phrase previews `--ticker CSL`. After `asx sweep`, the next `probe all system tickers` previews `--ticker SWEEP`.
- `daily asx` records `ticker` on the preview, and the built command ignores it. The date flag is the only ticker-independent selector.

The chat Probe button and `/run probe_all_system_tickers` also pass `--ticker BHP`. Pass `ticker=` (empty value) to omit `--ticker` and let the script read distinct document tickers. `max_tickers` stays 0.

The chat Sort button uses an empty argument string, so it omits `--ticker` and classifies every ticker, with `--only-unsorted`. The Operations Sort button uses the args box, so the default box sorts `BHP` only.

## Conflict guard

For a mutating action that is not a dry-run, cockpit looks at the newest 200 job rows.

These eight ids block one another: `full_history`, `update_ticker_financials`, `rebuild_ticker_financials`, `daily_marketindex`, `daily_asx_marketwide`, `asx_enrichment_sweep`, `resume_pending`, `recover_headed`.

`probe_all_system_tickers`, `asx_enrichment_chunked`, and the sort action conflict only with another queued or running job of the same id. `audit_ticker_financials` skips this guard.

A row conflicts when its status is `queued` or `running`, `ended_at` is empty, and `started_at` is missing, unparseable, or at most 24 hours old. A start time exactly 24 hours ago still conflicts. One second older does not. Status `success` does not conflict.

## Quality gate

After a mutating, non-dry-run process exits 0, cockpit loads JSON reports and logs `Quality gate: PASS` or `FAIL`. The job row status stays `success`. A failing gate does not change the exit code.

Report paths are the values after `--report`, `--daily-report`, `--download-report`, and `--rollup-report`. `recover_headed` also loads `reports/marketindex_headed_recovery_report.json`. Paths are resolved under `financial-engine_v2`. A missing or non-object file is logged as a warning. When every report is missing, the gate fails with `no report JSON found for quality gate`.

The first loaded object is the primary report. A primary `status` other than `success` fails the gate. Extra checks:

| Action | Failure |
|---|---|
| `update_ticker_financials` | `after.rows` is 0 or missing |
| `full_history` | backfill totals `found`, `inserted`, and `processed` are all 0 |
| `daily_asx_marketwide` | discovery `found`, insert `inserted`, and processing `processed` are all 0; or `request_fail > 0` with `inserted == 0` |
| `daily_marketindex` | when `settings.skip_download` is false, the download object needs `quality_gate.passed` and `downloaded` at least its `min_download_count` |
| `asx_enrichment_sweep` | `totals.days_completed` is 0, or `totals.errors` is greater than 0 |
| `rebuild_ticker_financials` | `selected_count` is 0, or it is positive and `processed_count` is 0 |
| `resume_pending` | `totals.errors` is greater than 0 |
| `recover_headed` | `selected_total` is 0, or `recovered` is 0 while `failed` is greater than 0 |
| sort action | `results` is non-empty and the sum of `classified_count` is 0 |
| `probe_all_system_tickers`, `asx_enrichment_chunked` | primary `status` only |

`audit_ticker_financials` has a low-confidence check in the gate function, and `execute_action` skips the gate because the action is read-only.

## Doctor

`/actions doctor` runs `ActionRegistry.doctor`. Optional `check_help=true|false` (default true) and `action_id=<id>` (alias `action`).

Each row needs the resolved Python path and the script file to exist. With help checks on, `<python> <script> --help` must exit 0 within 25 seconds, with working directory `financial-engine_v2`. A bool argument that builds the same command for true and false is reported as `bool_args_no_effect`. That warning still leaves the row ok.

The report's top-level `ok` is false when any row fails, two actions share a script, or preflight fails. Preflight checks:

- Each expected output directory is writable, or its nearest existing parent is writable.
- `DATABASE_URL`. When unset, the doctor uses the SQLite file `data/fe_local.db` under `financial-engine_v2`. Non-SQLite URLs skip the file check and pass. A SQLite file must exist and contain tables `documents` and `asx_periodic_financials`.
- Ollama at `COCKPIT_OLLAMA_URL`, else `OLLAMA_URL`, else `http://localhost:11434`. Required models are `COCKPIT_LLM_MODEL` when set, `EXTRACT_MODEL` or `llama3:latest`, and `EMBED_MODEL` or the code fallback. A dead server or a missing model fails preflight.

Help-check failure and a missing SQLite file fail doctor even when the scripts import.

## `/read` and `/prompt`

`/read <path>` reads through `FileIndexer`. Roots come from `paths.allow_roots`, resolved from the process working directory at startup. The checked-in config lists `.`, `./reports`, and the repository data directory. `/` and the user home directory are dropped. A relative path is resolved from the current working directory and must stay inside a root. `/etc/hosts` is rejected with `path not allowed`.

` max_chars=N` is honored only as the final suffix, clamped to 1000–100000. The default cap is 16000 characters. The chat log prints at most 14000 characters of the snippet. Chat history stores the path and the returned count, and stores the body only in the live log line.

`/prompt` copies `last_prompt` from the previous chat response that carried a prompt string. It writes `reports/cockpit/prompts/prompt_<YYYYmmdd_HHMMSS>.txt` using local time. Clipboard tools, in order, are `wl-copy`, `xclip`, `xsel`, and `pbcopy`. With none of them, the file write is the result.

`/confirm` on a pending `__access_request__` changes session access and does not call the action registry.
