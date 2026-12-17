# Experiment records

A read-only collection of quantitative experiments on Indian market data, mostly exchange-traded funds listed on the NSE. Each experiment is one YAML file. Each file is typed and checked against a published JSON Schema, and it reads on its own: the question asked, how it was tested, on what data, the verdict, and the figures behind it.

A pre-registered experiment's record is written by the code that ran it and changes only when it is rerun. Other records were written once from their write-ups. Either way, this repository's history keeps every earlier version.

## Layout

| Path                                   | What it is                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------- |
| `records/<family>/<slug>.yaml`         | One record per experiment, filed under its family. The file name is its `slug`  |
| `schema/experiment-record.schema.json` | The JSON Schema every record is checked against (draft 2020-12)                 |
| `docs/`                                | The field-by-field format, the rules the schema cannot express, how to check it |

## Reading a record

Every record has these fields. The full reference is in [docs/architecture/platform/data-models.md](docs/architecture/platform/data-models.md).

| Field                     | Meaning                                                                                                                                      |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `format`                  | The version of the record format, now 1                                                                                                      |
| `slug`, `title`, `family` | Its id (lower-case words joined by hyphens), a readable title, and its family (below)                                                        |
| `question`                | What the experiment asked, in one or two sentences                                                                                           |
| `method`                  | How it was tested, one sentence per step. For a pre-registered experiment, these are the rule and the test as they were fixed before the run |
| `data`                    | What it ran on, and over which dates                                                                                                         |
| `ran_on`                  | When it ran. Absent for two early experiments whose date was not kept                                                                        |
| `verdict`, `verdict_text` | The outcome in one word (below), and in at most 240 characters                                                                               |
| `metrics`                 | Two to six headline figures, each a `label`, a `value` and sometimes a `note`. Values are text, written as they were reported                |
| `tags`                    | Topic words                                                                                                                                  |

A pre-registered experiment (a "recipe") adds these four fields (format 1):

| Field        | Meaning                                                                                                                                                                                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `test`       | The one primary test it is judged on (below). Absent when the data could not support the test                                                                                                                                                                            |
| `tables`     | Named tables of the figures behind the metrics: `columns`, and `rows` of text or numbers                                                                                                                                                                                 |
| `notes`      | What the run noted, one sentence each                                                                                                                                                                                                                                   |
| `provenance` | `code_hash` (SHA-256 over the experiment's code and everything it imports), `data_hash` (over the data it read), `first_day` and `last_day` of that data, `registered_hash` (SHA-256 of the rule text as fixed before the run), and `libraries` (each library's version) |

A **format 2** record tests several named cases in one experiment: it keeps `tables`, `notes` and `provenance`, and has a non-empty `tests` list in place of `test`. Each case carries the primary-test fields below plus a `name`; the record's verdict is `edge` when every case passed, `mixed` when some did and `no-edge` when none did.

| Field        | Meaning                                                                                                                                                                                                                                                                  |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `test`       | The one primary test it is judged on (below). Absent when the data could not support the test                                                                                                                                                                            |
| `tables`     | Named tables of the figures behind the metrics: `columns`, and `rows` of text or numbers                                                                                                                                                                                 |
| `notes`      | What the run noted, one sentence each                                                                                                                                                                                                                                    |
| `provenance` | `code_hash` (SHA-256 over the experiment's code and everything it imports), `data_hash` (over the data it read), `first_day` and `last_day` of that data, `registered_hash` (SHA-256 of the rule text as fixed before the run), and `libraries` (each library's version) |

A field with no value is left out, never written as `null` or empty.

## Verdicts

| Verdict        | Meaning                                                                                                                            |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `edge`         | The effect passed the test fixed beforehand. A reason to design a proper test, never a reason to trade                             |
| `mixed`        | Something showed (a p below 0.05 on its own), but it failed another part of the bar: the batch adjustment, the halves, or the cost |
| `no-edge`      | Not distinguishable from chance, or not better than the comparison                                                                 |
| `data-limited` | Not judged: the data could not support the test                                                                                    |
| `baseline`     | A comparison others are measured against, such as buy-and-hold or random picks; not a rule under test                              |
| `descriptive`  | Describes what happened, with no test of a rule                                                                                    |
| `data-check`   | A check of the stored data against an independent record                                                                           |

## The primary test

A pre-registered experiment fixes its rule, its one primary test and its bar before it runs. `registered_hash` is the hash of that text. Its `test` holds:

- **`statistic` and `unit`:** what was measured, and the unit of `effect`, the halves, `cost` and `rule_net` (for example "return per day").
- **`effect`:** the measured effect over the whole sample, in that unit.
- **`p_value`:** the share of a null distribution at least as extreme as the effect. The null comes from shuffled, shifted or randomly chosen versions of the same data, as `method` describes.
- **`p_adjusted` and `batch_size`:** the p after Holm's adjustment across the `batch_size` experiments tried together. Trying many ideas makes a small p likely by chance; the adjustment pays for that. A batch size of 1 means the test was counted alone.
- **`first_half` and `second_half`:** the same effect in the two halves of the data, split at a date fixed beforehand. An effect that is real should show the same sign in both.
- **`n`:** the sample size.
- **`cost`, `trades` and `rule_net`:** the trading charges the effect is read against, whether the rule trades at all, and, when given, the rule's own return after charges.

The verdict follows from those fields:

- **`edge`:** `p_adjusted` below 0.05, the effect and both halves share one sign, and the effect beats the charges. Where `rule_net` is given, beating the charges means a positive `rule_net`.
- **`mixed`:** `p_value` below 0.05 without all of that.
- **`no-edge`:** otherwise.

## Families

| Family                          | What it holds                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------ |
| `strategy-backtests`            | Trading rules replayed over history against random picks and buy-and-hold                        |
| `signal-studies`                | Whether volatility, option and positioning figures predict the Nifty 50 ETF                      |
| `option-rules`                  | Option and futures rules tested on end-of-day contract data                                      |
| `allocation`                    | Holding a chosen basket: rebalancing rules, minimum trade size, basket choice                    |
| `risk`                          | Trend-filter overlays and Monte Carlo ranges of outcomes                                         |
| `data-checks`                   | Checks of the stored prices against the exchange's own records                                   |
| `calendar-and-event-effects`    | Whether days a rule names, such as the turn of the month or a gap day, earn more than other days |
| `cross-asset-and-macro-signals` | Whether the rupee, crude, US yields, gold or volume predict the Nifty 50 ETF                     |
| `cross-section-rules`           | Rules for choosing among ETFs, against the same number chosen at random                          |
| `volatility-forecast`           | Whether features from intraday candles improve a 21-day volatility forecast                      |
| `regime-labs`                   | Strategies and features by market regime, numbered experiment sweeps and hypothesis families      |

## Checking the records

Any JSON Schema validator that reads YAML will do, for example:

```bash
check-jsonschema --schemafile schema/experiment-record.schema.json records/*/*.yaml
```

The schema checks the shape. A few rules it cannot express are listed in [docs/architecture/platform/invariants.md](docs/architecture/platform/invariants.md); the code that writes the records enforces them.

## What a record never holds

Only derived statistics: effects, p-values, percentiles, returns of simulated rules. No price series, positions, holdings or account data.

Nothing here is investment advice. Most records say that the idea tested did not work.
