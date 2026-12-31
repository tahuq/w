# xuzit

xuzit is a TypeScript utility that inspects DNS records for zsk sweep issues and returns a precise exit code.

xuzit - zsk sweep for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xuzit sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
xuzit [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
xuzit [pass] record #2: wildcard records do not match names that exist with other ty
xuzit [repair] record #3: a CNAME cannot coexist with other records at the same name
xuzit [note] record #4: trailing dots make a name absolute; without one it may be co
xuzit [repair] record #5: TXT records longer than 255 bytes are split into several str
xuzit [pass] record #6: TTLs are cached by resolvers, so lowering one takes effect o
xuzit [note] record #7: SPF allows at most 10 DNS lookups during evaluation
xuzit [repair] record #8: wildcard records do not match names that exist with other ty
xuzit [note] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
