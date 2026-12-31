# nuxid

I wrote nuxid after the third time shrinkwrap leak in version strings broke a release; it is one TypeScript file.

nuxid - shrinkwrap leak for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nuxid sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
nuxid [pass] version #1: a leading v is common in tags but not part of the semver gra
nuxid [repair] version #2: pre-release versions sort before the release with the same c
nuxid [note] version #3: numeric pre-release identifiers compare numerically, others 
nuxid [note] version #4: build metadata after + is ignored for precedence
nuxid [pass] version #5: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

nuxid only handles shrinkwrap leak for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
