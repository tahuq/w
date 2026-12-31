# wezuf

wezuf exists because chacha coverage on TLS certificates kept going wrong in our scripts.

wezuf - chacha coverage for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wezuf sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
wezuf [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
wezuf [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
wezuf [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
wezuf [pass] certificate #4: intermediate certificates must be sent by the server; client
wezuf [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
wezuf [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
wezuf [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
wezuf [note] certificate #8: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
