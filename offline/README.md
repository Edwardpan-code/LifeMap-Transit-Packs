# LifeMap offline data packs

Two read-only data packs ship inside the LifeMap iOS app and work without a network connection. They are published here so that anyone can obtain the exact databases the app uses, as the Open Database License requires.

They contain only public geographic data. They hold no user locations, journeys, photos, accounts or analytics.

| Pack | File in this repository | Bytes | SHA-256 |
|---|---|---|---|
| City / country pack v24 | [`region-pack/v24/RegionPack.lmrp`](region-pack/v24/RegionPack.lmrp) | 10,498,410 | `49d5f8675cbf6b2ce90086fd8b9830cd0e46747fa72b96ed3f5a445875ce9071` |
| Rail station pack (Overture 2026-11-18.0) | [`rail-stations/2026-11-18.0/RailStations.lmrs`](rail-stations/2026-11-18.0/RailStations.lmrs) | 2,553,670 | `03887d01d3483d023c71849ce3c4de9365cf7b372ef428333fd5d56021319c1c` |

The files are byte-for-byte the copies bundled in the app (`SHA256SUMS` lists both hashes). When the app ships a new version of a pack, the new version is added next to the old one; old versions stay here.

## City / country pack (`RegionPack.lmrp`, v24)

**What it is.** One layer of city boundaries that covers the land of every country, plus country outlines. For each city it stores a name, its country, a population figure and a centre point. The app uses it to tell which city and country a location falls in.

- 197 countries, 64,555 cities, 91,350 boundary parts; coordinates in 1/10,000 degree.
- Embedded source line: `Overture Maps Divisions 2026-10-21.0; GeoNames cities500; simplified 1500 m; content 369236d62f9b`.

**Sources.**

| Source | Version | Used for | License |
|---|---|---|---|
| [Overture Maps Foundation](https://overturemaps.org) Divisions theme (`division_area`, `division`) | release `2026-10-21.0` | City and country boundaries, administrative names | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Overture builds this theme mainly from OpenStreetMap (© OpenStreetMap contributors, ODbL), with some boundaries from geoBoundaries, Esri Community Maps contributors and LINZ (Land Information New Zealand), each [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [GeoNames](https://www.geonames.org) `cities500` and `countryInfo` | download of 2026-11-29 (GeoNames has no version numbers) | City names, populations and centre points | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [OurAirports](https://ourairports.com/data/) airport list | as bundled in LifeMap | Placing each major airport inside the city it serves | Public Domain |

**How it was made.** A LifeMap build script reads the Overture Divisions files and GeoNames, then:

1. Takes the second administrative level as the city layer. Where that level is missing, it falls back to the level above.
2. Cleans names (removes administrative suffixes, fixes known transliteration errors), names each block after its largest GeoNames place, and merges neighbouring blocks with the same name. Satellite towns and airports join the city they belong to. Very small unnamed hamlets (under 5 km²) are removed.
3. Applies a per-country table of layer choices, merges, renames and territorial assignments. This is editorial work by LifeMap. It is not a statement by any data source.
4. Simplifies the geometry to about 1.5 km, keeps one answer where blocks overlap, and builds country outlines that share simplified borders.
5. Writes the binary format below.

## Rail station pack (`RailStations.lmrs`)

**What it is.** Points for railway stations and halts (including intercity and high-speed rail), metro, light-rail and monorail stations, and tram stops worldwide. Each point has a type and a name. The app checks whether a journey starts and ends near a station.

- 185,193 stations: 116,995 rail, 24,878 metro / light rail / monorail, 43,320 tram. 5,419 of them are mapped only as platforms or stop positions.
- Embedded source line: `Overture Maps 2026-11-18.0 base/infrastructure (OpenStreetMap, ODbL); © OpenStreetMap contributors`.

**Sources.**

| Source | Version | License |
|---|---|---|
| [Overture Maps Foundation](https://overturemaps.org) Base theme, type `infrastructure` (passed through from OpenStreetMap) | release `2026-11-18.0` | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), © OpenStreetMap contributors |

**How it was made.**

1. Select transit features of class `railway_station`, `railway_halt` or `subway_station`, plus OpenStreetMap `railway=tram_stop`. Also select platforms and stop positions tagged `train`, `subway`, `light_rail`, `tram` or `monorail=yes`.
2. Merge records of the same type and name that lie within about 300 m of each other, using the average position.
3. Keep platform-only stations only where no proper station lies within 400 m.
4. Name: the English name, or the local name when there is no English one. When the local name is Chinese and differs from the English name, it follows the English name after a `0x1F` separator.
5. Sort by 0.05° grid cell and write the binary format below.

## File formats

Both files share an outer wrapper: ASCII `LMRZ`, then a little-endian `u32` with the inflated size, then raw DEFLATE (no zlib header). Python: `zlib.decompress(data[8:], -15)`. All integers inside are little-endian.

**`LMRS` (rail stations, version 1)**

```
header  24 B  "LMRS", u16 version (1), u16 0, u32 station count, u32 names offset,
              u32 source offset, u16 source length, u16 0
station 10 B  i32 latitude, i32 longitude (1e-6 degree), u8 kind (0 rail, 1 metro, 2 tram),
              u8 name byte length; sorted by 0.05° cell (latitude cell, then longitude cell)
names         UTF-8, one after another, in station order
source        UTF-8 source line
```

**`LMRP` (cities and countries, version 2)**. Coordinates are integers in 1/`quantum` degree.

```
header   56 B  "LMRP", u16 version (2), u16 countries, u32 cities, u32 parts, u32 quantum,
               u32 source offset, u16 source length, u16 0, u32 offsets of the countries,
               cities, parts, geometry and strings sections, u32 offset of the outlines
               section, u32 0. String offsets are relative to the strings section.
country   8 B  2 ASCII code, u8 flags, u8 name length, u32 name offset
city     28 B  u32 name offset, u8 name length, u8 0, u16 country (0xFFFF = none),
               u32 population, i32 centre lat, i32 centre lon, u32 first part, u16 part count, u16 0
part     24 B  u32 city, i32 minLat, minLon, maxLat, maxLon, u32 geometry offset
geometry       per part: varint ring count; per ring a varint point count, then zig-zag varint
               (lon, lat) steps, the first step from (minLon, minLat)
outlines       u32 quantum, u32 world tolerance metres, u32 records, u32 polygons;
               record 12 B: 2 ASCII code, u8 flags (bit 0: has detail polygons), u8 0,
               u16 country (0xFFFF = disputed area with no country), u16 polygon count, u32 first polygon;
               polygon 24 B: u8 kind (0 home, 1 overseas, 2 detail), u8 0, u16 0,
               i32 minLat, minLon, maxLat, maxLon, u32 geometry offset (from the end of the
               polygon table; same ring encoding as above)
strings        UTF-8
```

## License

Both packs are **derivative databases** of OpenStreetMap data and are made available under the **[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)**. Individual contents are under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The CC BY 4.0 components (GeoNames, geoBoundaries, Esri Community Maps, LINZ) are included with the attribution below. Any use of these packs must keep these notices.

**Attribution**

- © OpenStreetMap contributors. Data available under the Open Database License. See [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright).
- Overture Maps Foundation, [overturemaps.org](https://overturemaps.org) (Divisions release 2026-10-21.0; Base release 2026-11-18.0).
- geoBoundaries, [geoboundaries.org](https://www.geoboundaries.org), CC BY 4.0.
- Esri Community Maps contributors, CC BY 4.0.
- Land Information New Zealand (LINZ), CC BY 4.0.
- GeoNames, [geonames.org](https://www.geonames.org), CC BY 4.0.
- OurAirports, [ourairports.com](https://ourairports.com), Public Domain.

City groupings, names and territorial assignments in the city pack reflect LifeMap's editorial choices. They are not endorsed by any of the sources above.

License texts: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode).
