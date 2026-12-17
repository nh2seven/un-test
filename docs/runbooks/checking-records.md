# Runbook: Checking the records

Design: [../architecture/platform/invariants.md](../architecture/platform/invariants.md)

## Locally

With [check-jsonschema](../references/external-resources.md#validation) installed:

```bash
check-jsonschema --schemafile schema/experiment-record.schema.json records/*/*.yaml
```

The file-name and `format` checks are the CI workflow's second step. Run the same Python there with PyYAML installed.

## In CI

The workflow runs on every push and pull request. It installs check-jsonschema and PyYAML, then runs two steps:

1. It validates every record against the schema.
2. It checks that each file sits at `records/<family>/<slug>.yaml` for its own family and slug, with `format` 1 or `format` 2 (multi-test records).

With no records yet, both steps pass and say so.

## Failure modes

| Report                                         | Cause                                                       | Fix                                                                  |
| ---------------------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------- |
| A schema error naming a file and a field       | The record does not match the schema                        | Regenerate it at the source; never hand-edit (the Rule in AGENTS.md) |
| `… is filed at … but is <family>/<slug>`       | The file was moved or renamed by hand                       | Move it back, or regenerate                                          |
| `… has format N`                               | A record from a newer writer than the schema in this commit | Commit the schema that came with it                                  |
| `… has format 2 without a tests list…`        | A format-2 record was edited or written without its tests   | Regenerate it at the source; never hand-edit                         |
| `schema/experiment-record.schema.json` missing | Records committed without the schema                        | Commit the schema from the same export                               |
