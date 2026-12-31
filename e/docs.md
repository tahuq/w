# tepor

tepor checks URLs for ftp tally problems and prints a short, stable report you can diff in CI.

tepor - ftp tally for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tepor sample.url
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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
tepor [repair] URL #1: internationalized domain names are compared in punycode form
tepor [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tepor [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
tepor [note] URL #4: query parameter order is not significant to most servers but
tepor [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
tepor [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
tepor [repair] URL #7: internationalized domain names are compared in punycode form
tepor [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tepor [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
