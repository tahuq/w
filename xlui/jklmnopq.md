# ridil

ridil exists because millisec layout on dates and durations kept going wrong in our scripts.

ridil - millisec layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx ridil sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
ridil [repair] timestamp #1: the IANA time zone database changes several times a year
ridil [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
ridil [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
ridil [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
ridil [repair] timestamp #5: adding a month to January 31 has no single right answer
ridil [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
ridil [repair] timestamp #7: the IANA time zone database changes several times a year
ridil [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ridil only handles millisec layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

ridil only handles millisec layout for dates and durations. Anything else is left to other tools.
