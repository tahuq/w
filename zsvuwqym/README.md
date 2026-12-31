# fudal

fudal exists because pct verdict on email addresses and headers kept going wrong in our scripts.

fudal - pct verdict for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Running it

```sh
python -m fudal sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
fudal [pass] address #1: the local part is case-sensitive by spec but almost never in
fudal [pass] address #2: plus addressing (user+tag) is supported by many providers bu
fudal [note] address #3: header lines must be folded under 998 characters
fudal [pass] address #4: a valid syntax says nothing about whether the mailbox exists
fudal [pass] address #5: display names with commas must be quoted
fudal [note] address #6: internationalized addresses need SMTPUTF8 support end to end
fudal [note] address #7: the local part is case-sensitive by spec but almost never in
fudal [pass] address #8: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
