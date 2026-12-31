# xatot

xatot exists because template catalog on URLs kept going wrong in our scripts.

xatot - template catalog for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xatot sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
xatot [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
xatot [pass] URL #2: query parameter order is not significant to most servers but
xatot [repair] URL #3: internationalized domain names are compared in punycode form
xatot [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
xatot [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xatot only handles template catalog for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
