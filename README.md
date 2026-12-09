# Saint Lucia — OpenStreetMap places and cities

The named places and the cities of **Saint Lucia** (LC), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 5,475 places in 1 part(s) of this repository
- 553 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **11 towns** and 542 smaller settlements, 553 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Anse La Raye | town | 13.9406 | -61.0427 |
| Canaries | town | 13.9041 | -61.0668 |
| Castries | town | 14.0096 | -60.9902 |
| Choiseul | town | 13.7741 | -61.0498 |
| Dennery | town | 13.9110 | -60.8897 |
| Gros Islet | town | 14.0801 | -60.9525 |
| Laborie | town | 13.7509 | -60.9954 |
| Micoud | town | 13.8200 | -60.8976 |
| Soufrière | town | 13.8541 | -61.0586 |
| Vieux Fort | town | 13.7277 | -60.9528 |
| Vieux Fort | town | 13.7287 | -60.9524 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
