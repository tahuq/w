# quzoz

I wrote quzoz after the third time infinity leak in YAML documents broke a release; it is one TypeScript file.

quzoz - infinity leak for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

Background. Tabs are not allowed for indentation, only spaces. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx quzoz sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:tahuq/w
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
quzoz [pass] document #1: tabs are not allowed for indentation, only spaces
quzoz [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
quzoz [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
quzoz [pass] document #4: anchors and aliases can expand exponentially (the billion la
quzoz [note] document #5: a document can hold several streams separated by ---
quzoz [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
quzoz [repair] document #7: tabs are not allowed for indentation, only spaces
quzoz [repair] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
quzoz [pass] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

quzoz only handles infinity leak for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
