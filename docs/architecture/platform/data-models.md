# Data Models

Status: format 1. The JSON Schema is `schema/experiment-record.schema.json` (draft 2020-12). Unknown fields are refused at every level.

Diagram: [record-structure.mmd](../../diagrams/record-structure.mmd).

## The record

One YAML file per experiment at `records/<family>/<slug>.yaml`. Fields marked "optional" are left out when absent, never written as `null` or empty.

| Field          | Type                 | Required | Notes                                                                                 |
| -------------- | -------------------- | -------- | ------------------------------------------------------------------------------------- |
| `format`       | integer              | yes      | 1                                                                                     |
| `slug`         | string               | yes      | Lower-case letters and digits in words joined by single hyphens; equals the file name |
| `title`        | string               | yes      | Not blank                                                                             |
| `family`       | string               | yes      | One of the ten families below; equals the folder name                                 |
| `question`     | string               | yes      | Not blank                                                                             |
| `method`       | list of strings      | yes      | At least one sentence; none blank                                                     |
| `data`         | string               | yes      | Not blank                                                                             |
| `ran_on`       | date (`YYYY-MM-DD`)  | optional | Absent only for experiments whose date was not kept                                   |
| `verdict`      | string               | yes      | One of the verdicts below; never `not-run-yet`                                        |
| `verdict_text` | string               | yes      | 1 to 240 characters                                                                   |
| `metrics`      | list of metric       | yes      | 2 to 6                                                                                |
| `report`       | string               | optional | The name of a longer report kept elsewhere                                            |
| `doc`          | string               | yes      | The title of the design write-up kept elsewhere                                       |
| `tags`         | list of strings      | yes      | At least one; none blank                                                              |
| `chart`        | string               | optional | The name of a chart kept elsewhere                                                    |
| `test`         | primary test         | optional | Pre-registered runs only                                                              |
| `tables`       | map of name to table | optional | Pre-registered runs only; at least one when present                                   |
| `notes`        | list of strings      | optional | Pre-registered runs only; at least one when present                                   |
| `provenance`   | provenance           | optional | Pre-registered runs only                                                              |

**Families:** `strategy-backtests`, `signal-studies`, `option-rules`, `allocation`, `risk`, `data-checks`, `calendar-and-event-effects`, `cross-asset-and-macro-signals`, `cross-section-rules`, `volatility-forecast`.

**Verdicts:** `edge`, `mixed`, `no-edge`, `data-limited`, `baseline`, `descriptive`, `data-check`. The README says what each means.

### Metric

| Field   | Type   | Required | Notes                          |
| ------- | ------ | -------- | ------------------------------ |
| `label` | string | yes      | Not blank                      |
| `value` | string | yes      | Not blank; written as reported |
| `note`  | string | optional | Not blank when present         |

### Primary test

| Field         | Type    | Required | Notes                                                               |
| ------------- | ------- | -------- | ------------------------------------------------------------------- |
| `statistic`   | string  | yes      | What was measured                                                   |
| `unit`        | string  | yes      | The unit of `effect`, the halves, `cost` and `rule_net`             |
| `effect`      | number  | yes      | Finite                                                              |
| `p_value`     | number  | yes      | Above 0, at most 1                                                  |
| `p_adjusted`  | number  | yes      | Above 0, at most 1, never below `p_value`; Holm across the batch    |
| `batch_size`  | integer | yes      | At least 1; the tests counted together, this one included           |
| `first_half`  | number  | optional | Finite; the effect in the first half                                |
| `second_half` | number  | optional | Finite; the effect in the second half                               |
| `n`           | integer | yes      | At least 1                                                          |
| `cost`        | number  | optional | Not negative; the charges the effect is read against; 0 when absent |
| `trades`      | boolean | optional | Whether the rule trades; false when absent                          |
| `rule_net`    | number  | optional | Finite; the rule's own return after charges                         |

### Table

| Field     | Type                              | Required | Notes                                         |
| --------- | --------------------------------- | -------- | --------------------------------------------- |
| `columns` | list of strings                   | yes      | At least one; none blank; each named once     |
| `rows`    | list of lists of string or number | yes      | Each row as long as `columns`; numbers finite |

### Provenance

| Field             | Type                   | Required | Notes                                                                       |
| ----------------- | ---------------------- | -------- | --------------------------------------------------------------------------- |
| `code_hash`       | string                 | yes      | Lower-case hex SHA-256 over the experiment's code and everything it imports |
| `data_hash`       | string                 | yes      | Lower-case hex SHA-256 over the data it read                                |
| `first_day`       | date                   | yes      | The data's first day                                                        |
| `last_day`        | date                   | yes      | The data's last day; not before `first_day`                                 |
| `registered_hash` | string                 | yes      | Lower-case hex SHA-256 of the rule text as fixed before the run             |
| `libraries`       | map of name to version | optional | Absent for runs made before versions were kept; none blank when present     |

## Rules the schema cannot express

The writer enforces these before a record is written; CI checks the first two again ([invariants.md](invariants.md)).

- The file is at `records/<family>/<slug>.yaml` for its own `family` and `slug`.
- `format` is 1.
- A record with `test`, `tables` or `notes` has `provenance`.
- A record with `provenance` has `ran_on`, not before `provenance.last_day`.
- A record with `provenance` is `data-limited` exactly when it has no `test`.
- The text limits above: blank strings, the metric count, the length of `verdict_text`, the ranges of p and the hash pattern.
