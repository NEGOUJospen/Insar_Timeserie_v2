# Spec Step 3 — AOI Selection (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/aoi_selection.py` (called from `notebooks/01_aoi_selection.ipynb`)

Selects the area of interest from the Cameroon admin shapefile by walking
admin1 → admin2 → admin3, applies a 0.02° buffer for downstream subswath
selection, and persists both the selected and buffered polygons as
GeoJSON. For v2 the persisted AOI is **Foumban** (Ouest → Noun →
Foumban). This spec is **identical to its v1 counterpart**; the AOI
output feeds Step 4 (ASF query, Mode A) or Step 6 (inventory, Mode B).

---

## 3.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `data/shapefiles/cameroon.shp`, `config/parameters.yaml` |
| Outputs | `aoi/aoi_selected.geojson`, `aoi/aoi_buffered.geojson`, `aoi/aoi_preview.html` (Folium) |
| Wall-clock | < 30 s |
| Memory | < 1 GB |

## 3.2 Algorithm

```
load shapefile (geopandas.read_file)
rename columns via aoi.field_mapping  →  region / departement / arrondissement
list admin1 (region)                  →  user picks 1 (or YAML pin)
filter to that admin1
list admin2 (departement)             →  user picks 1 (or YAML pin)
filter to that admin2
list admin3 (arrondissement)          →  user picks 1 (or YAML pin)
selected_polygon = the chosen feature's geometry (.unary_union if multi-row)
buffered_polygon = selected_polygon.buffer(aoi.buffer_deg)   ← 0.02°
reproject both to working_crs (EPSG:4326)
write aoi_selected.geojson, aoi_buffered.geojson
render Folium preview with AOI + buffer + Cameroon outline
```

The interactive walk can be bypassed by setting
`aoi.region`, `aoi.departement`, `aoi.arrondissement` in
`parameters.yaml` (preferred for reproducible runs from the notebook).

## 3.3 Authoritative parameters

```yaml
aoi:
  source_crs:   "EPSG:32633"
  working_crs:  "EPSG:4326"
  buffer_deg:   0.02
  geojson_precision: 6
  field_mapping:
    Région:     region
    Départeme:  departement     # 10-byte DBF truncation
    Arrondisse: arrondissement  # 10-byte DBF truncation
  admin1_field: region
  admin2_field: departement
  admin3_field: arrondissement

  # v2 default — persisted Foumban selection (script may override interactively)
  region:         "Ouest"
  departement:    "Noun"
  arrondissement: "Foumban"
```

| Parameter | Value | Why |
|---|---|---|
| `source_crs` | EPSG:32633 (UTM 33N) | native shapefile CRS |
| `working_crs` | EPSG:4326 (WGS84 lon/lat) | required for web mapping |
| `buffer_deg` | 0.02 (~2 km) | subswath selection only — burst selection uses the un-buffered polygon |
| `geojson_precision` | 6 | ~11 cm at equator |

## 3.4 Foumban selection (v2 default)

| Field | Value |
|---|---|
| `region` | Ouest |
| `departement` | Noun |
| `arrondissement` | Foumban |
| Bounds (WGS84) | 10.7235°E – 11.0144°E, 5.5672°N – 5.8676°N |
| Surface area | ≈ 880 km² (computed in EPSG:32633) |

## 3.5 Outputs schema

| File | Format | Content |
|---|---|---|
| `aoi/aoi_selected.geojson` | GeoJSON FeatureCollection (1 feature) | EPSG:4326 polygon with attributes `region`, `departement`, `arrondissement`, `area_km2` |
| `aoi/aoi_buffered.geojson` | GeoJSON FeatureCollection (1 feature) | EPSG:4326 buffered polygon (+ 0.02°) |
| `aoi/aoi_preview.html` | Folium HTML | basemap toggle (ESRI World Imagery + OSM), AOI fill (red), buffer dashed outline (orange), Cameroon admin1 boundaries (grey) |

## 3.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use `Région` / `Département` / `Arrondissement` directly | Apply `field_mapping` rename **immediately after** `read_file` so downstream code only ever sees `region`/`departement`/`arrondissement` |
| Forget the `.cpg` declares UTF-8 — accents take 2 bytes | DBF caps at 10 *bytes*; map the *truncated* keys (`Départeme`, `Arrondisse`) |
| Buffer in EPSG:4326 (degrees) and assume metres | A 0.02° buffer ≈ 2 km only near the equator; explicitly note this in the docstring |
| Pass the GeoDataFrame's `__geo_interface__` to `folium.GeoJson` if it has Timestamp columns | Pass `gpd.GeoDataFrame(geometry=gdf.geometry, crs=gdf.crs).__geo_interface__` (v1 hit this in Step 19) |
| Skip writing `aoi_buffered.geojson` | Step 4 (ASF query, Mode A) and Step 7 (burst selection) both need it |

## 3.7 Validation gates

- `aoi_selected.geojson` contains exactly **1** feature.
- AOI total bounds are within Cameroon territory (lon 8–17°E, lat 1.6–13°N).
- For the v2 Foumban selection, bounds match within ±0.001°: `[10.7235, 5.5672, 11.0144, 5.8676]`.
- `aoi_buffered.geojson` total bounds are larger than `aoi_selected.geojson`'s by ≈ 0.02° on each side.
- The Folium preview renders without `Object of type Timestamp is not JSON serialisable`.
- After `field_mapping` rename, the GeoDataFrame has columns
  `{region, departement, arrondissement, geometry}` (and possibly other
  ASCII columns); none of `{Région, Départeme, Arrondisse}` remain.

## 3.8 Notebook conventions

`notebooks/01_aoi_selection.ipynb`:

- First cell: `%load_ext autoreload` + `%autoreload 2` (mandatory after every script refactor).
- Restart the kernel after editing `scripts/aoi_selection.py` —
  autoreload only refreshes top-level changes; class hierarchies in
  `geopandas` cache stale references.
- Print AOI bounds, area_km2, and a 1-line summary at the end of the
  notebook.

---

*Next:* [Step 4 — ASF query (Mode A) — automatic SLC discovery from shapefile](spec_step4_asf_query.md) (to be written)

If running in Mode B (local archive), Step 4 and Step 5 are skipped;
proceed directly to [Step 6 — Scene-level inventory](spec_step6_data_inventory.md) (to be written).
