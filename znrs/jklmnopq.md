# gotuk

gotuk exists because lambert health on geographic coordinates kept going wrong in our scripts.

gotuk - lambert health for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m gotuk sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
gotuk [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
gotuk [note] point #2: degrees-minutes-seconds strings use several symbol conventio
gotuk [repair] point #3: polygons that cross the antimeridian need special handling
gotuk [pass] point #4: ring winding order matters in GeoJSON RFC 7946
gotuk [note] point #5: WGS84 and web mercator coordinates look alike but are not in
gotuk [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gotuk only handles lambert health for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

gotuk only handles lambert health for geographic coordinates. Anything else is left to other tools.
