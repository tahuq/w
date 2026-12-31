# rukoj

rukoj is a TypeScript utility that inspects version strings for invalid catalog issues and returns a precise exit code.

rukoj - invalid catalog for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rukoj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, pre-release versions sort before the release with the same core version.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid.

## Sample output

```
rukoj [pass] version #1: a leading v is common in tags but not part of the semver gra
rukoj [pass] version #2: pre-release versions sort before the release with the same c
rukoj [pass] version #3: numeric pre-release identifiers compare numerically, others 
rukoj [pass] version #4: build metadata after + is ignored for precedence
rukoj [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
rukoj [repair] version #6: leading zeros in numeric fields are invalid
rukoj [repair] version #7: a leading v is common in tags but not part of the semver gra
rukoj [pass] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

rukoj only handles invalid catalog for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
