# rocom

I wrote rocom after the third time md5 recap in TLS certificates broke a release; it is one Python file.

rocom - md5 recap for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Running it

```sh
python -m rocom sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
rocom [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
rocom [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
rocom [note] certificate #3: intermediate certificates must be sent by the server; client
rocom [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
rocom [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
rocom [pass] certificate #6: the subject CN is ignored by modern clients when a SAN exten
rocom [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
rocom [repair] certificate #8: PEM bundles can hold certificates in any order, but servers 
rocom [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
