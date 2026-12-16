# Analysis Report Schema

`validate_analysis_report` checks one drafted analysis report before anyone treats it as reviewed output. It checks field shape, optional evidence ids, and a citation-count ratio. Ingest, the HTTP API, and the cockpit do not call it.

Implementation: `validate_analysis_report` and `validate_evidence_bundle` in `financial-engine_v2/backend/app/services/analysis_report_schema.py`. CLI: `financial-engine_v2/scripts/validate_analysis_report.py`. Fixtures: `financial-engine_v2/scripts/fixtures/analysis_report_schema/`.

## Report fields

The report is a JSON object. Extra keys are ignored. These keys are required:

| Field | Rule |
| --- | --- |
| `thesis_summary`, `bull_case`, `bear_case`, `valuation_view` | String that is non-empty after stripping whitespace. Each one is one claim slot. |
| `key_risks`, `near_term_catalysts` | List of non-empty strings. Each non-empty item is one claim slot. `[]` is valid and adds no slots. |
| `financial_health_score`, `news_sentiment_score` | Parsed with `float()`. Inclusive range `[0, 100]`. Numeric strings such as `"78"` pass. JSON `true` / `false` pass as `1.0` / `0.0`. |
| `action_label` | One of `accumulate`, `no_action`, `reduce`, `watch`. Match is case-sensitive. |
| `citations` | Non-empty list of objects. |

A missing key is reported once, in a sorted `Missing required report fields` list. `action_label` and `citations` are checked again when they are absent, so `{}` also reports the label enum error and the empty-citations error. Prose fields, lists, and scores are type-checked only when the key is present.

A blank string (`"  "`) fails the prose rule and is not a claim slot. A list that contains a blank string fails the list rule. Non-blank siblings in that list still count as slots. A string stored in `key_risks` fails the list rule and adds no slots.

## Coverage

```text
cited_claim_count / nontrivial_claim_count
```

`cited_claim_count` is the number of citation objects whose `claim` is a non-empty string. The wording of `claim` is unused in the ratio. A citation whose text does not appear in the report still counts. A whitespace `claim` does not count, and that citation also errors with `citations[i].claim is required.`

`nontrivial_claim_count` is the number of claim slots above. Zero slots yields coverage `1.0`.

Each citation object also needs `evidence_ids`: a non-empty list of non-empty strings. Repeating the same id inside one citation is valid. A non-object citation is an error and does not count.

The default minimum is `0.95`. Coverage below that minimum is an error. Coverage equal to the minimum passes (`19 / 20` at `0.95` passes). Coverage may exceed `1.0` when there are more non-empty citation claims than slots (`9 / 8` is `1.125` and passes).

The error text rounds both numbers to three decimals (`0.125 < 0.950`). The comparison uses the raw floats. A threshold of `0.9500001` against a ratio of `0.95` fails with the text `0.950 < 0.950`.

`ok` is true when `errors` is empty. Warnings stay on a passing result.

Action warnings, both of which leave `ok` true:

- `accumulate` and `financial_health_score < 40`. A score of `40` does not warn. A missing or unparsable score contributes `0` to this warning. Missing scores warn beside the missing-fields error. An unparsable score warns beside `must be numeric in [0, 100]`.
- `reduce` with both scores `> 70`. `70` does not warn. One score above `70` and the other at `70` does not warn.

## Evidence bundle

`--evidence` is optional. With no bundle, `evidence_validation` is `null` and citation ids are not looked up. The shipped valid fixture passes that way.

When a bundle is passed it must be a JSON object with a non-empty `evidence` list. Each item is an object with:

| Field | Rule |
| --- | --- |
| `evidence_id` | Non-empty string, unique in the list. A later copy errors. Appending a repeat of `E1` to the three-item fixture reports `evidence[3].evidence_id must be unique`. The first id stays in the lookup set. |
| `source_type` | One of `asx_announcement`, `financial_statement`, `macro`, `news`. Case-sensitive. |
| `source_id` or `source_url` | At least one non-empty string. The fixture supplies both. |
| `confidence` | Parsed with `float()`, inclusive range `[0, 1]`. Numeric strings pass. |
| `content` | Non-empty string. |

`query`, `generated_at`, `timestamp`, and entity fields are not read.

A bundle with no `financial_statement`, no `asx_announcement`, or no `news` item produces a warning. `macro` is allowed and its absence does not warn.

Ids named by citations and absent from the bundle are one sorted error: `Citations reference unknown evidence_ids: ['E999']`. An invalid bundle adds `Evidence bundle is invalid.` and prefixes each bundle error with `evidence: `. An empty `evidence` list returns stats without an id set, so every cited id is then unknown.

## CLI

Run it with paths relative to `financial-engine_v2/`. The script changes to that directory on import, so those relative paths also resolve when the shell is at the repo root. A path that was relative to the repo root, such as `financial-engine_v2/scripts/fixtures/...`, is not found after that change. Absolute paths work from any directory.

```bash
cd financial-engine_v2
python3 scripts/validate_analysis_report.py \
  --report scripts/fixtures/analysis_report_schema/report_valid.json \
  --evidence scripts/fixtures/analysis_report_schema/evidence_bundle_valid.json
```

`--min-citation-coverage` defaults to `0.95` and must be inside `[0, 1]`. That check happens before the files are read. `0` is inside the range and turns the ratio off: the low-coverage fixture then exits `0` with coverage `0.125`. `1` accepts the valid fixture, whose coverage is `1.0`.

The function itself does not clamp the minimum. A direct call with a negative minimum lets a low ratio pass.

| Exit | When |
| --- | --- |
| `0` | JSON result with `ok: true`. |
| `2` | JSON result with `ok: false`. |
| `1` | Missing file, JSON parse error, or `--min-citation-coverage` outside `[0, 1]`. No result JSON. |

Tests: `python3 -m unittest scripts/test_analysis_report_schema.py` from `financial-engine_v2/`.

## Checked examples

Checked against `validate_analysis_report` and the CLI on this tree. The valid fixture has four prose fields, two risks, and two catalysts: eight slots and eight citations.

| Input | Result |
| --- | --- |
| Valid fixture plus `evidence_bundle_valid.json` | `ok`, coverage `1.0`, no warnings. CLI exit `0`. |
| Valid fixture, no evidence file | `ok`, `evidence_validation: null`. CLI exit `0`. |
| `report_low_coverage.json` (one citation) plus the valid bundle | `Citation coverage gate failed: 0.125 < 0.950`. CLI exit `2`. |
| Same low-coverage file with `--min-citation-coverage 0` | `ok`, coverage `0.125`. CLI exit `0`. |
| `report_unknown_evidence_id.json` (`E999`) plus the valid bundle | `Citations reference unknown evidence_ids: ['E999']`. Coverage stays `1.0`. CLI exit `2`. |
| Eight valid citations whose `claim` text is `not the report text` | `ok`, coverage `1.0`. |
| Seven of the eight fixture citations | Coverage `0.875`, gate fails at `0.95`. |
| Nine citations against the eight fixture slots | Coverage `1.125`, `ok`. |
| Twenty slots and nineteen citations, minimum `0.95` | `ok`. A minimum of `0.9500001` fails. |
| `action_label` `accumulate`, score `40` | `ok`, no warning. Score `39.999` warns and stays `ok`. |
| `action_label` `reduce`, scores `70` and `70` | No warning. Both `70.1` warns and stays `ok`. Scores `71` and `70` do not warn. |
| `action_label` `Watch` | Error lists `['accumulate', 'no_action', 'reduce', 'watch']`. |
| Empty `key_risks` and `near_term_catalysts`, four citations | Four slots, coverage `1.0`, `ok`. |
| JSON array report | `Report must be a JSON object.` CLI exit `2`. |
| `--min-citation-coverage 1.5` | CLI exit `1`, message `--min-citation-coverage must be in [0, 1].` |
| `--report financial-engine_v2/scripts/fixtures/...` from the repo root | CLI exit `1`, file not found. |
