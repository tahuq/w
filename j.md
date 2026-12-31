# zitem

zitem is a Python utility that inspects email addresses and headers for footer rollup issues and returns a precise exit code.

zitem - footer rollup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m zitem sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
zitem [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
zitem [repair] address #2: the local part is case-sensitive by spec but almost never in
zitem [note] address #3: display names with commas must be quoted
zitem [pass] address #4: a valid syntax says nothing about whether the mailbox exists
zitem [note] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zitem only handles footer rollup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
