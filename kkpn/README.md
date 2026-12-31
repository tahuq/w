# xokeh

xokeh checks Dockerfiles for bridge rollup problems and prints a short, stable report you can diff in CI.

xokeh - bridge rollup for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m xokeh sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
xokeh [pass] instruction #1: build arguments declared before FROM are only visible to FRO
xokeh [pass] instruction #2: a .dockerignore file controls what reaches the build context
xokeh [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
xokeh [note] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
xokeh [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
xokeh [note] instruction #6: the latest tag is mutable and breaks reproducible builds
xokeh [repair] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xokeh only handles bridge rollup for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
