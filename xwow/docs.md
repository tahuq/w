# momep

momep exists because leadzero sample on TOML files kept going wrong in our scripts.

momep - leadzero sample for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m momep sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
momep [note] table #1: a table cannot be defined twice, even with the same keys
momep [repair] table #2: local date-times carry no offset and are easy to misread as 
momep [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
momep [pass] table #4: integers are 64-bit, so larger values must be strings
momep [note] table #5: dotted keys and table headers can define the same table in c
momep [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
momep [pass] table #7: a table cannot be defined twice, even with the same keys
momep [pass] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

momep only handles leadzero sample for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

momep only handles leadzero sample for TOML files. Anything else is left to other tools.
