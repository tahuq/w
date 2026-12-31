# tiqes

tiqes exists because secp256r1 metrics on TLS certificates kept going wrong in our scripts.

tiqes - secp256r1 metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tiqes sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
tiqes [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
tiqes [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
tiqes [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
tiqes [pass] certificate #4: intermediate certificates must be sent by the server; client
tiqes [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
tiqes [repair] certificate #6: public certificate lifetimes are capped and keep getting sho
tiqes [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
tiqes [repair] certificate #8: the subject CN is ignored by modern clients when a SAN exten
tiqes [pass] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
