# qubox

qubox exists because reputation ranking on email addresses and headers kept going wrong in our scripts.

qubox - reputation ranking for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m qubox sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
qubox [repair] address #1: plus addressing (user+tag) is supported by many providers bu
qubox [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
qubox [note] address #3: a valid syntax says nothing about whether the mailbox exists
qubox [repair] address #4: the local part is case-sensitive by spec but almost never in
qubox [pass] address #5: display names with commas must be quoted
qubox [repair] address #6: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qubox only handles reputation ranking for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
