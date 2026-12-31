# tenant-isolation-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check tenant-isolation-audit`. This repository is archived.

Review multi-tenant design notes for isolation and access-control gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-tenant-filter` | high | Tenant filter is missing | Require tenant predicate on all scoped data access |
| `shared-resource` | medium | Shared resource detected | Document isolation controls and access policies |
| `missing-access-test` | low | Cross-tenant access test is missing | Add tests for denied cross-tenant access |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/tenant-isolation-audit.git
cd tenant-isolation-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
query all accounts tenant_filter missing shared bucket access_test none
```

```bash
tenant-isolation-audit examples/sample.txt
```

```text
# tenant-isolation-audit report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `missing-tenant-filter` in `line:1`: tenant filter is missing
  - next: Require tenant predicate on all scoped data access.
- **medium** `shared-resource` in `line:1`: shared resource detected
  - next: Document isolation controls and access policies.
- **low** `missing-access-test` in `line:1`: cross-tenant access test is missing
  - next: Add tests for denied cross-tenant access.
```

A record that passes every check looks like this:

```text
query accounts tenant_filter required bucket per-tenant access_test cross-tenant denied
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/tenant_isolation_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
