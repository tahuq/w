# qenij

qenij checks TOML files for keypath roster problems and prints a short, stable report you can diff in CI.

qenij - keypath roster for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qenij sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
qenij [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
qenij [note] table #2: dotted keys and table headers can define the same table in c
qenij [note] table #3: local date-times carry no offset and are easy to misread as 
qenij [pass] table #4: a table cannot be defined twice, even with the same keys
qenij [note] table #5: inline tables cannot span multiple lines in TOML 1.0
qenij [note] table #6: integers are 64-bit, so larger values must be strings
qenij [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qenij only handles keypath roster for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
