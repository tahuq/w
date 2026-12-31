# hocuh

hocuh exists because latest lineage on Dockerfiles kept going wrong in our scripts.

hocuh - latest lineage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hocuh sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
hocuh [note] instruction #1: a .dockerignore file controls what reaches the build context
hocuh [note] instruction #2: the latest tag is mutable and breaks reproducible builds
hocuh [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
hocuh [note] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
hocuh [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
hocuh [repair] instruction #6: build arguments declared before FROM are only visible to FRO
hocuh [pass] instruction #7: a .dockerignore file controls what reaches the build context
hocuh [note] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
