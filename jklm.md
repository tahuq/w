# wakof

wakof is a TypeScript utility that inspects DNS records for dnskey outline issues and returns a precise exit code.

wakof - dnskey outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wakof sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, wildcard records do not match names that exist with other types.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
wakof [repair] record #1: TXT records longer than 255 bytes are split into several str
wakof [pass] record #2: wildcard records do not match names that exist with other ty
wakof [pass] record #3: a CNAME cannot coexist with other records at the same name
wakof [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
wakof [note] record #5: trailing dots make a name absolute; without one it may be co
wakof [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
wakof [pass] record #7: TXT records longer than 255 bytes are split into several str
wakof [pass] record #8: wildcard records do not match names that exist with other ty
wakof [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
