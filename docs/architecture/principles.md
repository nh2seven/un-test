# Architecture Principles

Status: in use — read this before any other doc in this directory.

## 1. A record changes the way it was made

A pre-registered experiment's record is produced by the code that ran it, together with the hashes of that code, the data it read and the rule it ran under. A catalogue record was written once from its write-up and has no provenance. In practice:

- A record with provenance changes only by a rerun, which replaces the file.
- A record without provenance is corrected by a commit that passes CI.
- The repository's history is the list of earlier versions, so a record has no "supersedes" field.
- The schema arrives from the same writer as the pre-registered records.

## 2. A record reads on its own

Everything needed to understand an experiment is in its file: the question, the method, the data and window, the verdict, the figures and, for a pre-registered run, the primary test and its tables. In practice:

- No record depends on another record.

## 5. Nothing names where a record was run

No project, person, tool, page or document behind a record appears in it or in these docs. A record has no field for a link out. The writer refuses a record that would name its source, and no such record is committed here.

## 3. Typed and versioned

Every record has a `format` and validates against the published JSON Schema. A change that an older reader cannot read raises `format`. In practice:

- CI validates every record on every push.
- The rules the schema cannot express are listed once, in [platform/data-models.md](platform/data-models.md#rules-the-schema-cannot-express).

## 4. Derived statistics only

The repository is public. A record holds effects, p-values, percentiles, simulated returns and descriptions; never price series, positions, holdings or account data.
