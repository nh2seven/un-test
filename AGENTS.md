# AGENTS.md — experiment records

> Repo-root guide, loaded automatically every session here. This repository is a read-only collection of typed experiment records: the records, the JSON Schema they follow, and the guide to reading them. Start at [docs/\_index.md](docs/_index.md).

## Project Overview

Each file under `records/` is one quantitative experiment on Indian market data, written as YAML and checked against `schema/experiment-record.schema.json`. There are two kinds. A pre-registered experiment (a recipe) is written by the code that ran it, with its primary test and provenance. A catalogue experiment was written once from its write-up. Nothing in a record needs anything outside this repository to be read.

- **Tagline:** experiments run, written down, typed.

## The Rule

> **A record names nothing about where it was run.**

No project, person, tool, page or document behind a record appears in it. There are no links out and no internal names, and no field exists for them. A record is about an experiment, not about who ran it. The rule applies to every field, the notes and tables included, and to these docs.

The way a record changes depends on its kind:

- **A recipe record carries provenance** (the hashes of the code, the data and the rule it ran under), so it changes only by a rerun, which replaces the file. A hand edit would make those hashes describe something the record no longer says. That holds for typos too.
- **A catalogue record has no provenance**, so a correction is a commit that keeps the record valid.

Either way, this repository's history keeps the earlier version.

A close second: every record validates against the published schema, and CI checks it on every push. See [docs/architecture/principles.md](docs/architecture/principles.md).

## Invariants

Concrete, enforceable rules distilled from every doc in `docs/architecture/` — not guidelines, and not optional. A new invariant lands with a check that enforces it, in the same change; otherwise it is a rule noted in the data models, not an invariant. Full list: [docs/architecture/platform/invariants.md](docs/architecture/platform/invariants.md).

## Documentation Conventions

- **Docs stay terse and objective** — state what a thing is for, nothing else.
- **A decision lives in its doc, once.**
- **Docs never reference code** in another repository, and never name the repository the records come from.
- **Docs stay current.** Drift caught while doing unrelated work gets fixed immediately.
- **The schema is not edited here.** It arrives with the records, from the same writer; a format change raises the records' `format`.
- **Segregate docs just enough, not more.**

## Start Here

What exists: the guide ([README.md](README.md)), the format reference, the invariants and a CI check. The records and the schema arrive by commit from the writer. Before changing anything:

1. Read [docs/\_index.md](docs/_index.md), then [docs/architecture/principles.md](docs/architecture/principles.md).
2. Read [docs/architecture/platform/data-models.md](docs/architecture/platform/data-models.md) for the format.
3. Re-check this file; it grows as the repository does.

## Documentation

Docs are navigated by index-hopping, not a flat table: `docs/_index.md` is the entry point, and every subdirectory has its own `_index.md`.

| Path                 | What's there                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| `README.md`          | How to read a record: fields, verdicts, the primary test, families                                        |
| `records/`           | One YAML record per experiment, `records/<family>/<slug>.yaml`                                            |
| `schema/`            | The JSON Schema the records follow                                                                        |
| `docs/_index.md`     | Docs entry point                                                                                          |
| `docs/architecture/` | `principles.md`, `platform/` (the format and its invariants); `pipeline/` and `roadmap/` hold nothing yet |
| `docs/checklist.md`  | What is designed, built and tested                                                                        |
| `docs/research/`     | Nothing yet                                                                                               |
| `docs/diagrams/`     | Mermaid source only (`.mmd`)                                                                              |
| `docs/runbooks/`     | Checking the records, locally and in CI                                                                   |
| `docs/references/`   | External links only                                                                                       |
| `docs/archive/`      | Superseded docs, kept for history                                                                         |

**Diagrams.** When a doc describes how data relates, that explanation gets a Mermaid diagram in `docs/diagrams/`, linked from the section it illustrates, and is updated in the same change as the thing it describes.

**Runbooks.** Every component documented in `docs/architecture/` gets a runbook in `docs/runbooks/`.

**References.** Anything outside this repository is a link in `docs/references/`. **No link under `docs/references/` is fetched or browsed autonomously**; it is there for a person to open.

## MCP Servers

None.
