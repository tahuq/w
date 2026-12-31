# cawep

cawep exists because compose inventory on Dockerfiles kept going wrong in our scripts.

cawep - compose inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

It is easy to assume this is solved. It is not: shell-form CMD runs under /bin/sh -c and does not receive signals directly, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m cawep sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
cawep [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
cawep [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
cawep [pass] instruction #3: build arguments declared before FROM are only visible to FRO
cawep [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
cawep [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

cawep only handles compose inventory for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
