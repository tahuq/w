# qiron

qiron is a Python utility that inspects URLs for unreserved quota issues and returns a precise exit code.

qiron - unreserved quota for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m qiron sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
qiron [pass] URL #1: internationalized domain names are compared in punycode form
qiron [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
qiron [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qiron [note] URL #4: default ports (80, 443) are usually dropped in canonical for
qiron [repair] URL #5: query parameter order is not significant to most servers but
qiron [note] URL #6: percent-encoding is case-insensitive in hex digits but many 
qiron [note] URL #7: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qiron only handles unreserved quota for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

qiron only handles unreserved quota for URLs. Anything else is left to other tools.
