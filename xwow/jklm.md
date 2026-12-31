# zudok

zudok exists because disjoint layout on geographic coordinates kept going wrong in our scripts.

zudok - disjoint layout for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

The short version: distance on a sphere is not Euclidean; haversine is the usual approximation. Also, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m zudok sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling.

## Sample output

```
zudok [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
zudok [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
zudok [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
zudok [note] point #4: WGS84 and web mercator coordinates look alike but are not in
zudok [pass] point #5: ring winding order matters in GeoJSON RFC 7946
zudok [note] point #6: polygons that cross the antimeridian need special handling
zudok [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
zudok [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
zudok [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zudok only handles disjoint layout for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
