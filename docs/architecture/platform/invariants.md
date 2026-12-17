# Invariants

Status: formats 1 and 2. Follows [principles.md](../principles.md).

**The law of this list:** a new invariant lands with a check that enforces it, in the same change. A rule nothing here checks is listed in [data-models.md](data-models.md#rules-the-schema-cannot-express) instead.

Implementation scope: all three are checked by the CI workflow on every push and pull request; the workflow has not run on GitHub yet ([the checklist](../../checklist.md)).

1. **Every record validates against `schema/experiment-record.schema.json`.** See [data-models.md](data-models.md).
2. **Every record is filed at `records/<family>/<slug>.yaml` for its own family and slug.** See [data-models.md](data-models.md#rules-the-schema-cannot-express).
3. **Every record's `format` is 1 or 2.** Format 1 carries one optional `test`; format 2 carries a non-empty `tests` list and provenance, and no single `test`. See [principles.md](../principles.md#3-typed-and-versioned).
