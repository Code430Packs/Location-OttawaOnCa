# Ottawa, Ontario, Canada

The city of Ottawa for [Code 430](https://github.com/Code430Game/Code430Game), one map pack per
district, built from OpenStreetMap.

| District | Pack | Area | Version |
|---|---|---|---|
| Centretown | `packs/centretown` (`code430.ottawa-centretown`) | chunks x -7..6, z -7..6 on Ottawa's grid (about 3.6 × 3.6 km), around Parliament Hill, the Rideau Canal and the 417 | 0.12.0 |
| Glebe | `packs/glebe` (`code430.ottawa-glebe`) | chunks x -7..6, z 7..13 (south of Centretown): the Glebe, Lansdowne, Dow's Lake | 0.9.0 |
| Hintonburg | `packs/hintonburg` (`code430.ottawa-hintonburg`) | chunks x -14..-8, z -7..6 (west of Centretown): Hintonburg, Mechanicsville | 0.9.0 |

Districts join each other in the game where their borders meet (add-district-stitching): roads cut at a border are
listed in `border.v0.json` and joined to the neighbour's. More districts join as their own packs,
using Ottawa's pinned origin (lat 45.4200027, lon -75.6950007) and a border on its 256 m chunk
grid; see `regions/README.md`. Centretown moved onto the grid in 0.3.0 (border chunks
[-7, -7, 7, 7]).

## Rebuild a district
From a checkout of the game at the commit in `code430.json`:

```
cd <game>/tools
uv run python -m osm_import --region <this repo>/regions/centretown.json \
  --pack-out <this repo>/packs/centretown --pack-version <next version> --build-stamp
```

The importer refuses a re-export that would move the origin. Bump the version as the template
says (`python -m pack_tools version check` tells you which bump a change needs), then open a
pull request.

## Releases
Tag `<district>-v<version>` (for example `centretown-v0.2.0`); CI validates the pack and
publishes a zip and its sha256. The game pins a release in its `packs.lock.json`.

## History
This repository's history was split out of the game repository, where the pack was built
until October 2026; `Code430Game/Code430Game#N` in commit messages are that repository's pull
requests.

## Licence
The map data is © OpenStreetMap contributors and available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (see `LICENSE.md`).
Elevation: High Resolution Digital Elevation Model (HRDEM), Natural Resources Canada, under the
[Open Government Licence - Canada](https://open.canada.ca/en/open-government-licence-canada).
