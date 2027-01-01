# Data of Swiss Rail Pilot derived from OpenStreetMap

The iOS game **Swiss Rail Pilot** runs on real Swiss railway lines. Part of its data was made from
[OpenStreetMap](https://www.openstreetmap.org/copyright). As the licence of OpenStreetMap asks, these derived databases
are offered here, under the same licence, to anyone.

**Licence:** these databases are made available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in individual contents of the
databases are licensed under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

**Credit to give:** © OpenStreetMap contributors (ODbL). Terrain heights, building shapes and roofs: © swisstopo.
Alignments and stations: Federal Office of Transport.

State of the game data: 2027-01-01. The game is not linked to any railway company.

## Archives, one per line

| Archive | Line | Length | Size |
|---|---|---|---|
| [albula.zip](albula.zip) | Filisur – St-Moritz (Albula) | 38.9 km | 0.5 MB |
| [bern_olten.zip](bern_olten.zip) | Berne – Olten (ligne nouvelle) | 63.0 km | 2.5 MB |
| [bernina.zip](bernina.zip) | St-Moritz – Campocologno (Bernina) | 57.0 km | 0.7 MB |
| [brig_andermatt.zip](brig_andermatt.zip) | Brig – Andermatt (Furka) | 66.8 km | 1.1 MB |
| [chambrelien_chaux_de_fonds.zip](chambrelien_chaux_de_fonds.zip) | Chambrelien – La Chaux-de-Fonds | 19.8 km | 0.4 MB |
| [geneva_coppet.zip](geneva_coppet.zip) | Genève – Coppet | 14.7 km | 0.9 MB |
| [gotthard_north.zip](gotthard_north.zip) | Erstfeld – Göschenen | 29.9 km | 0.4 MB |
| [gotthard_south.zip](gotthard_south.zip) | Airolo – Biasca | 46.6 km | 0.9 MB |
| [lausanne_vevey.zip](lausanne_vevey.zip) | Lausanne – Vevey (Lavaux) | 19.2 km | 1.0 MB |
| [neuchatel_chambrelien.zip](neuchatel_chambrelien.zip) | Neuchâtel – Chambrelien | 11.0 km | 0.4 MB |
| [yverdon_neuchatel.zip](yverdon_neuchatel.zip) | Yverdon-les-Bains – Neuchâtel | 37.1 km | 1.1 MB |
| [zurich_lake.zip](zurich_lake.zip) | Zurich Stadelhofen – Rapperswil | 31.0 km | 1.8 MB |

Some lines are also driven the other way in the game: the same data, mirrored.

## Files of an archive

| File | What it holds |
|---|---|
| `route.json` | the line: alignment (Federal Office of Transport), profile, tunnels, speeds, signals, rack sections |
| `scenery.json` | origin of the coordinates, bridges, tunnels and galleries with their names, places |
| `tracks.json` | tracks within 60 m of the line, platforms |
| `roads.json` | roads and streets within 800 m, with their bridges |
| `landcover.json` | description of the land cover grid |
| `landcover.r8` | land cover: one byte per cell |
| `buildings.json` | buildings within 800 m: shapes from swissBUILDINGS3D, kinds from OpenStreetMap |
| `landmarks.json` | landmarks and station buildings: shapes from swissBUILDINGS3D, kinds from OpenStreetMap |
| `station_roofs.json` | roofs over the platforms: heights from swissSURFACE3D, platforms from OpenStreetMap |
| `level_crossings.json` | level crossings |
| `decor_signals.json` | signals of every track: those of OpenStreetMap (source osm), the game's own and those placed by rule |

- **Coordinates:** metres east and north of `origin_lv95_m` in `scenery.json`, in the Swiss system LV95 (EPSG:2056); heights
  in metres above sea level (LN02). Along the line, `chainage_m`, `from_m` and `to_m` count metres from its start.
- **`landcover.r8`:** `rows` × `cols` bytes, first row at the north edge; each byte is an index into `classes`. The sizes are in
  `landcover.json`.
- The field `note` of most files explains their columns. The field `attribution` gives their sources.

## What does not come from OpenStreetMap

These data were made for a game, not for operating trains. **Do not use them for safety or for real operation.** In
particular, these were estimated or invented:

- what the signals show, and the place of many signals: OpenStreetMap does not have them all, and the files do not tell them
  apart one by one;
- the profile inside tunnels and over bridges, and the length of some platforms;
- the position of some tracks, eased by up to half a metre, and the switches of the game;
- the kind of a building where OpenStreetMap gives none.

## En français

Données du jeu Swiss Rail Pilot tirées d'OpenStreetMap, offertes sous la même licence (ODbL 1.0), une archive par ligne. À citer :
« © les contributeurs d'OpenStreetMap (ODbL) », et swisstopo pour le relief et les bâtiments. Une partie est estimée ou inventée pour
le jeu : ne pas s'en servir pour l'exploitation ferroviaire.
