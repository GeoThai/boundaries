# GeoThai boundaries

The boundaries of every province, district, and subdistrict of Thailand, on official DOPA codes.

ขอบเขตแผนที่จังหวัด อำเภอ เขต ตำบล และแขวงของประเทศไทย บนรหัสกรมการปกครอง (DOPA) ในรูปแบบ GeoJSON, TopoJSON, Datawrapper TopoJSON และไฟล์ ESRI Shapefile (`.shp`) สำหรับ QGIS และ ArcGIS

[👉 Downloads](https://geothai.fasu.dev/downloads/) · [👉 Map tool](https://geothai.fasu.dev/map/) · [👉 Releases](https://github.com/GeoThai/boundaries/releases)

## Features

- One shape per province (77), district (928) and subdistrict (7,425 shapes for 7,436 subdistricts)
- The codes and names of [GeoThai/data](https://github.com/GeoThai/data) on every shape, so a map needs no join
- Shared borders: the district and province shapes are dissolved from the subdistrict shapes, so the levels line up exactly
- GeoJSON per level, and one TopoJSON file with all three levels (about 1.5 MB gzipped)
- An ESRI Shapefile archive, `boundaries-shapefile.zip`, on GitHub Releases for QGIS and ArcGIS, with UTF-8 encoding (`.cpg`) and WGS 84 (`.prj`)
- Simplified to 5% of the points. Small islands stay

## Files

| File                                             | Content                                                   | Shapes |
| ------------------------------------------------ | --------------------------------------------------------- | ------ |
| [`provinces.geojson`](./provinces.geojson)       | Provinces                                                 | 77     |
| [`districts.geojson`](./districts.geojson)       | Districts, with `province_code`                           | 928    |
| [`subdistricts.geojson`](./subdistricts.geojson) | Subdistricts, with `district_code` and `province_code`    | 7,425  |
| [`boundaries.topojson`](./boundaries.topojson)   | The three levels as layers in one file                    | 8,430  |
| [`datawrapper/`](./datawrapper)                  | Lighter TopoJSON files for Datawrapper                    |        |
| [`manifest.json`](./manifest.json)               | Counts, simplification, shared shapes and the source file |        |

Coordinates have 4 decimal places, about 10 m.

Each GitHub Release also attaches `boundaries-shapefile.zip`. It holds all three levels, plus `LICENSE`, `NOTICE` and `manifest.json`. The archive is not stored in git.

A subdistrict shape has these properties:

```json
{
  "code": "100101",
  "codes": ["100101"],
  "district_code": "1001",
  "province_code": "10",
  "name_th": "พระบรมมหาราชวัง",
  "name_en": "Phra Borom Maha Ratchawang"
}
```

`codes` lists the subdistricts that the shape covers. The source lines date from 2022. After that, DOPA cut new khwaeng in Bangkok out of older ones. Seven shapes therefore cover more than one subdistrict. Such a shape has `"code": null` and no name. [`manifest.json`](./manifest.json) lists the seven.

## Usage

Pin a release, so the shapes do not change under you:

```js
const url =
  "https://cdn.jsdelivr.net/gh/GeoThai/boundaries@v2026.12.7/provinces.geojson";
const provinces = await (await fetch(url)).json();
```

To show the subdistricts of one province, filter the features by `province_code`.

### Datawrapper

Datawrapper takes a TopoJSON file of up to 2 MB as a custom base map. The files in [`datawrapper/`](./datawrapper) fit that limit:

| File                                   | Size                                  |
| -------------------------------------- | ------------------------------------- |
| `datawrapper/provinces.topojson`       | 182 kB                                |
| `datawrapper/districts.topojson`       | 604 kB                                |
| `datawrapper/subdistricts/84.topojson` | One file per province, 120 kB at most |

In Datawrapper, choose a choropleth map, then click Upload map. Match your data on the `code` column. The [map page](https://geothai.fasu.dev/map/) turns a table of Thai names into that column.

### Shapefile

Download `boundaries-shapefile.zip` from [Releases](https://github.com/GeoThai/boundaries/releases). Unzip it, then open the `.shp` file of a level in QGIS or ArcGIS.

A DBF field name holds at most 10 ASCII characters, so some GeoJSON properties get a shorter name:

| GeoJSON property | DBF field   |
| ---------------- | ----------- |
| `code`           | `code`      |
| `name_th`        | `name_th`   |
| `name_en`        | `name_en`   |
| `province_code`  | `prov_code` |
| `district_code`  | `dist_code` |
| `codes`          | `codes`     |

In the districts layer, `province_code` becomes `prov_code`. In the subdistricts layer, `district_code` becomes `dist_code`, `province_code` becomes `prov_code`, and `codes` becomes one space-separated string of at most 27 bytes.

Every layer ships a UTF-8 `.cpg` file, so Thai names open without encoding fixes in QGIS and ArcGIS. It also ships a WGS 84 `.prj` file (EPSG:4326). The 7 shared Bangkok shapes have an empty `code`, `name_th` and `name_en`, and `codes` lists all the covered codes.

## Packages and Tools

Use these packages and browser tools to draw maps or attach DOPA codes to your data:

- [`@geothai/maps`](https://github.com/GeoThai/maps): projected SVG maps from these shapes for JavaScript, React, Vue, and Svelte (`npm install @geothai/maps`).
- [`@geothai/core`](https://www.npmjs.com/package/@geothai/core): Thailand provinces, districts, subdistricts, postal codes, and Thai name matching (`npm install @geothai/core`, replaces deprecated `geothai`).
- [`@geothai/address-kit`](https://geothai.fasu.dev/address-kit/): Thai address forms with cascading fields, postal-first autofill, and autocomplete (`npm install @geothai/address-kit @geothai/core`).
- [Downloads](https://geothai.fasu.dev/downloads/): preview attributes and download GeoJSON, TopoJSON, Datawrapper TopoJSON, and `boundaries-shapefile.zip`.
- [Map](https://geothai.fasu.dev/map/) and [Match](https://geothai.fasu.dev/match/): convert Thai area names in CSV tables into 2-, 4-, and 6-digit DOPA codes in the browser.

## How it is built

A private pipeline builds these files from the OCHA COD-AB lines. The code stays private. These are the steps:

```mermaid
flowchart TD
  codab[OCHA COD-AB subdistrict lines<br/>Royal Thai Survey Department, 2022]
  registry[DOPA registry<br/>from GeoThai/data]
  link{Link each shape to a code}
  same[Same code, still active]
  old[Abolished code<br/>to its successors from a notice]
  new[New khwaeng without a shape<br/>to the one shape in its district]
  stop([Stop: no guess])
  dissolve[Dissolve districts and provinces<br/>from the same lines]
  simplify[Keep 5% of the points<br/>add codes and names]
  release(["GeoJSON, TopoJSON, and Shapefile"])

  codab --> link
  registry --> link
  link --> same
  link --> old
  link --> new
  link -- none of these --> stop
  same --> dissolve
  old --> dissolve
  new --> dissolve
  dissolve --> simplify --> release
```

[`manifest.json`](./manifest.json) lists the source file with its URL, SHA-256 and date, and the shapes that cover more than one subdistrict.

## Versions

A version is the date of the build in Thailand, such as `v2026.12.7`. If the source lines and the codes did not change, no release ships.

## License

The shapes are under [CC BY 3.0 IGO](./LICENSE), the license of the source.

The codes and names come from [GeoThai/data](https://github.com/GeoThai/data). That data is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Credit "GeoThai, from OCHA COD-AB and the Royal Thai Survey Department" in your work. The full credits are in [`NOTICE`](./NOTICE).
