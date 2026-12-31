# ravop

ravop is a Python utility that inspects TOML files for mixedarr rubric issues and returns a precise exit code.

ravop - mixedarr rubric for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ravop sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, a table cannot be defined twice, even with the same keys.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
ravop [note] table #1: local date-times carry no offset and are easy to misread as 
ravop [pass] table #2: a table cannot be defined twice, even with the same keys
ravop [note] table #3: dotted keys and table headers can define the same table in c
ravop [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
ravop [pass] table #5: integers are 64-bit, so larger values must be strings
ravop [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
ravop [note] table #7: local date-times carry no offset and are easy to misread as 
ravop [pass] table #8: a table cannot be defined twice, even with the same keys
ravop [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
