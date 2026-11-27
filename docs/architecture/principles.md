# Architecture Principles

Status: in use — read this before any other doc in this directory.

## 1. Records are generated, never written

A record is produced by the code that ran the experiment, together with the hashes of that code, the data it read and the rule it ran under. Nothing here edits a record. In practice:

- A correction is a rerun at the source, which replaces the file.
- The repository's history is the list of earlier runs, so a record has no "supersedes" field.
- The schema arrives with the records, from the same writer.

## 2. A record reads on its own

Everything needed to understand an experiment is in its file: the question, the method, the data and window, the verdict, the figures and, for a pre-registered run, the primary test and its tables. In practice:

- `report`, `doc` and `chart` are names of longer write-ups kept elsewhere: labels, not links.
- No record depends on another record.

## 3. Typed and versioned

Every record has a `format` and validates against the published JSON Schema. A change that an older reader cannot read raises `format`. In practice:

- CI validates every record on every push.
- The rules the schema cannot express are listed once, in [platform/data-models.md](platform/data-models.md#rules-the-schema-cannot-express).

## 4. Derived statistics only

The repository is public. A record holds effects, p-values, percentiles, simulated returns and descriptions; never price series, positions, holdings or account data.
