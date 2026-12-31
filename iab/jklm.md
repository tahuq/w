# powew

powew exists because cardinal baseline on geographic coordinates kept going wrong in our scripts.

powew - cardinal baseline for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/w/releases) and [wiki](https://github.com/tahuq/w/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m powew sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/tahuq/w
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
powew [note] point #1: polygons that cross the antimeridian need special handling
powew [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
powew [pass] point #3: WGS84 and web mercator coordinates look alike but are not in
powew [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
powew [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
powew [note] point #6: ring winding order matters in GeoJSON RFC 7946
powew [repair] point #7: polygons that cross the antimeridian need special handling
powew [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
powew [note] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
