# World Centroids API

> **Free, open dataset of geographic centers (centroids) for 196 world countries and territories.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Countries](https://img.shields.io/badge/Countries-196-blue.svg)]()
[![Formats](https://img.shields.io/badge/Formats-JSON%20%7C%20GeoJSON%20%7C%20CSV%20%7C%20SQL-orange.svg)]()
[![GitHub Pages](https://img.shields.io/badge/Website-Live-brightgreen)](https://middleofcountries.github.io/world-centroids-api/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

**[🌐 Live Site](https://middleofcountries.github.io/world-centroids-api/)** · **[Main Project](https://middleofcountries.github.io/)** · **[Issues](https://github.com/middleofcountries/world-centroids-api/issues)**

---

## What is this?

The geographic center (centroid) of a country is the area-weighted geometric center of its territory. This dataset provides centroid coordinates for every sovereign country and major territory, calculated using the **Area-Weighted Centroid** algorithm on WGS84 ellipsoid data from GADM 4.1 and Natural Earth.

## Quick Start

```js
// JavaScript / Fetch
const res  = await fetch('https://raw.githubusercontent.com/middleofcountries/world-centroids-api/main/data/centroids.json');
const data = await res.json();
const germany = data.countries.find(c => c.name === 'Germany');
console.log(germany.latitude, germany.longitude);
// → 51.106364  10.381494
```

```python
# Python
import urllib.request, json
url = 'https://raw.githubusercontent.com/middleofcountries/world-centroids-api/main/data/centroids.json'
with urllib.request.urlopen(url) as r:
    data = json.loads(r.read())
countries = data['countries']
turkey = next(c for c in countries if c['name'] == 'Türkiye')
print(turkey['latitude'], turkey['longitude'])
# → 39.245472  35.487361
```

```bash
# cURL
curl https://raw.githubusercontent.com/middleofcountries/world-centroids-api/main/data/centroids.json

# Download CSV
curl -O https://raw.githubusercontent.com/middleofcountries/world-centroids-api/main/data/centroids.csv

# Download GeoJSON
curl -O https://raw.githubusercontent.com/middleofcountries/world-centroids-api/main/data/centroids.geojson
```

## Data Files

| File | Format | Size | Description |
|------|--------|------|-------------|
| [`data/centroids.json`](data/centroids.json) | JSON | ~100KB | Full dataset with all fields |
| [`data/centroids.geojson`](data/centroids.geojson) | GeoJSON | ~120KB | FeatureCollection, compatible with QGIS, Mapbox, Leaflet |
| [`data/centroids.csv`](data/centroids.csv) | CSV | ~40KB | Spreadsheet-ready, importable to Excel / Pandas |
| [`data/centroids.sql`](data/centroids.sql) | SQL | ~80KB | SQLite / PostgreSQL INSERT statements |

## Data Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Official country name (English) |
| `slug` | string | URL-safe lowercase identifier |
| `latitude` | number | Centroid latitude, WGS84 decimal degrees |
| `longitude` | number | Centroid longitude, WGS84 decimal degrees |
| `capital` | string | Capital city |
| `population` | number | Population (2024 estimate) |
| `area_km2` | number | Total area in km² |
| `continent` | string | Continent name |
| `google_maps` | string | Google Maps link to centroid |
| `openstreetmap` | string | OpenStreetMap link |
| `detail_page` | string | Interactive country detail page |

## Sample Record

```json
{
  "name": "Germany",
  "slug": "germany",
  "latitude": 51.106364,
  "longitude": 10.381494,
  "capital": "Berlin",
  "population": 83794000,
  "area_km2": 357114,
  "continent": "Europe",
  "google_maps": "https://www.google.com/maps?q=51.106364,10.381494",
  "openstreetmap": "https://www.openstreetmap.org/?mlat=51.106364&mlon=10.381494&zoom=5",
  "detail_page": "https://middleofcountries.github.io/countries/right-in-the-middle-of-germany.html"
}
```

## Methodology

- **Algorithm:** Area-Weighted Centroid on WGS84 ellipsoid
- **Source data:** GADM 4.1 + Natural Earth boundary data
- **Coordinate system:** WGS84 (EPSG:4326) — same as GPS
- **Precision:** 6 decimal places (~11 cm)
- **Non-contiguous territories:** Area-weighted centroid of all polygons
- **Coverage:** 196 sovereign countries and territories
- **Last updated:** December 2026

## Use Cases

- 🗺 **GIS / Mapping** — Import GeoJSON directly into QGIS, ArcGIS, Mapbox, Leaflet
- 📊 **Data Science** — Load CSV into Pandas, R, Excel for spatial analysis
- 🔌 **Web APIs** — Fetch JSON for country-center features in web apps
- 🎓 **Education** — Geography lessons, map projections, distance calculations
- 📐 **Distance Calculations** — Use centroids as reference points for country-to-country distances

## Related Projects

| Project | Description |
|---------|-------------|
| [Middle of Countries](https://middleofcountries.github.io) | Interactive world map with all country centers |
| [Distance Between Countries](https://middleofcountries.github.io/distance-between-countries/) | Calculate distance between any two country centers |
| [Pole of Inaccessibility](https://middleofcountries.github.io/pole-of-inaccessibility/) | Farthest inland points from any ocean |


## Academic Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

> **Middle of Countries.** (2026). Middle of Countries: Geographic Centers (Centroids) of All Countries [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25569462

```
Middle of Countries. (2026). Middle of Countries: Geographic Centers
(Centroids) of All Countries [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25569462
```

## License

MIT License — free to use in commercial and non-commercial projects.
Attribution appreciated: link to `https://middleofcountries.github.io` or this repository.

## Contact

Questions, corrections, or pull requests: [GitHub Issues](https://github.com/middleofcountries/world-centroids-api/issues)
