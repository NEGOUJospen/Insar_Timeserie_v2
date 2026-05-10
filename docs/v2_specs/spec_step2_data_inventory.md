# Spec Step 2 — Data Inventory & Directory Structure (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Source of truth:** [`docs/PROJECT_DESCRIPTION.md`](../PROJECT_DESCRIPTION.md)
**This spec:** structural — defines on-disk schema for every artefact +
the canonical `parameters.yaml` schema. No executable logic. **Update
this spec before any script that adds a new artefact.**

---

## 2.1 Input data

### Sentinel-1 SLC archive (Mode B — local; v2 default for Foumban)

| Path | Content |
|---|---|
| `D:\These\Article_Yap\results\SLAVES\set1\` | 37 ESA-style ZIPs (`S1A_IW_SLC__1SDV_*.zip`) |
| Expected unique dates | 37 ZIPs → some duplicate dates → **38 candidate dates** before filter |
| After manual exclusions (§2.4) | **33 dates** |
| After pair-quality filtering (Step 16) | **29 dates** |

### Sentinel-1 SLC archive (Mode A — automatic ASF download)

When `inventory.source: "asf"`:

| Step | Process | Output |
|---|---|---|
| Step 4 | `asf_search.geo_search(intersectsWith=AOI.wkt, ...)` filtered by orbit + polarisation + date window | `inventory/asf_query.csv` |
| Step 5 | `pygmtsar.ASF.download(DATADIR, scene_names, subswath=2)` | SLC ZIPs in `<output_root>/slc_cache/` |

Subswath-only download yields ~300 MB/scene (vs ~8 GB full SAFE).

### Cameroon administrative shapefile

| Path | Content |
|---|---|
| `data/shapefiles/cameroon.shp` | 360 admin3 polygons, EPSG:32633 |
| Encoding | `.cpg` declares UTF-8 |
| DBF column quirk | accent characters double byte count → `Département` (11 chars / 12 bytes) truncates to **`Départeme`** (10 bytes); `Arrondissement` (14) → **`Arrondisse`** (10); `Région` (6 chars / 7 bytes) **fits** |

### ZIP reading strategy (no full extraction)

```
Step 1  open .zip in read mode (zipfile)
Step 2  read manifest.safe                    → scene-level metadata
Step 3  read annotation/*.xml (VV only)        → burst footprints
Step 4  decide relevant subswaths and bursts (intersect with AOI)
Step 5  extract ONLY relevant subswath .tiff and .xml to bursts/extracted/
Step 6  KEEP bursts/extracted/   ← v2 mandate (Step 9 §9.5)
```

Avoids ~8 GB / scene full extraction; ~300 MB / burst is enough.

## 2.2 Output directory tree

Output root: `D:\These\Article_Yap\results\insar_processing\` (configured
in `paths.output_root`). All sub-paths below are **relative to this root**.

```
.
├── slc_cache/                          ← Mode A only (auto-download target)
├── aoi/
│   ├── aoi_selected.geojson
│   ├── aoi_buffered.geojson
│   └── aoi_preview.html                ← Folium preview
├── inventory/
│   ├── asf_query.csv                   ← Mode A only
│   ├── slc_inventory.csv
│   └── scene_footprints_preview.html
├── bursts/
│   ├── burst_selection.csv
│   ├── burst_selection_summary.json
│   ├── burst_selection_preview.html
│   └── extracted/                      ← MUST PERSIST (PRM input_file refs)
├── dem/
│   ├── dem_cameroon_glo30.nc
│   ├── download_report.json
│   └── dem_preview.html
├── orbits/
│   └── (POEORB/RESORB EOF files)
├── stack/
│   ├── raw_stack/
│   │   ├── trans.grd
│   │   ├── trans_inv.grd               ← used by Step 19 geocoding
│   │   ├── PRM, SLC, LED files
│   │   └── log/                        ← .done markers
│   ├── preprocessing_report.json
│   └── preprocessing_preview.html
├── interferograms/
│   ├── pairs_list.csv
│   ├── pairs_summary.json
│   ├── baseline_graph.png
│   ├── psf/
│   │   ├── psfunction.nc               ← per-pixel stability score
│   │   └── psfunction.png
│   ├── goldstein/
│   │   ├── filter_report.json
│   │   ├── quality_metrics.csv
│   │   ├── *.nc                        ← per-pair filtered phase
│   │   ├── mlook_phase_grid.png        ← 8-pair grid (fig 6)
│   │   └── mlook_correlation_grid.png  ← 8-pair grid (fig 7)
│   └── restormer/                      ← empty (deferred)
├── unwrapped/
│   └── goldstein/
│       ├── *.nc                        ← per-pair unwrapped phase + conncomp
│       ├── unwrap_report.json
│       ├── quality_metrics.csv
│       ├── sbas_stack_correlation.png  ← fig 8
│       ├── sbas_unwrap_grid.png        ← fig 9
│       └── sbas_conncomp_grid.png      ← fig 10
├── displacement/
│   └── goldstein/
│       ├── _checkpoint_detrended.nc    ← ~5.7 GB
│       ├── displacement_timeseries.nc
│       ├── trend_phase.nc
│       ├── pairs_quality.csv
│       ├── sbas_trend_grid.png         ← fig 11
│       ├── sbas_phase_minus_trend_grid.png  ← fig 12
│       ├── sbas_pairs_quality.png      ← fig 13
│       ├── baseline_graph_best.png     ← fig 14
│       ├── best_sbas_phase_minus_trend_grid.png  ← fig 15
│       ├── best_sbas_conncomp_grid.png ← fig 16
│       └── sbas_displacement_grid.png  ← fig 17
├── velocity/
│   └── goldstein/
│       ├── velocity_linear.nc          ← linear regression + R²
│       ├── velocity_stl.nc             ← STL trend velocity
│       ├── stl_decomposition.nc        ← per-pixel trend/seasonal/residual
│       ├── velocity_stats.csv
│       ├── velocity_quality.csv
│       ├── sbas_velocity_2panel.png    ← fig 18
│       └── sbas_poi_timeseries.png     ← fig 19
├── velocity_ps/
│   └── goldstein/
│       ├── ps_displacement_timeseries.nc
│       ├── velocity_ps_linear.nc
│       ├── velocity_ps_stl.nc
│       ├── ps_phase_grid.png           ← fig 20
│       ├── ps_correlation_grid.png     ← fig 21
│       ├── ps_phase_filtered_grid.png  ← fig 22
│       ├── ps_stack_correlation.png    ← fig 23
│       ├── ps_displacement_grid.png    ← fig 24
│       ├── ps_velocity_2panel.png      ← fig 25
│       └── ps_poi_timeseries.png       ← fig 26
├── results/
│   ├── goldstein/
│   │   ├── velocity_goldstein.tif      ← AOI-clipped, EPSG:4326
│   │   ├── velocity_goldstein_mm_month.tif
│   │   ├── r_squared_goldstein.tif
│   │   ├── velocity_stl_goldstein.tif
│   │   ├── velocity_ps_goldstein.tif
│   │   ├── psfunction.tif
│   │   ├── velocity_goldstein.json     ← R²≥0.3 GeoJSON
│   │   ├── velocity_ps_goldstein.json
│   │   ├── velocity_goldstein.vtk      ← 3D viewer
│   │   ├── velocity_ps_goldstein.vtk
│   │   ├── velocity_goldstein.nc
│   │   ├── velocity_ps_goldstein.nc
│   │   ├── displacement_goldstein.nc   ← 29 dates, AOI clip
│   │   ├── timeseries_goldstein_at_pois.csv
│   │   ├── velocity_goldstein.png      ← fig 29 (full AOI)
│   │   ├── njintout_zoom_goldstein.png ← fig 30
│   │   ├── njintout_timeseries_goldstein.png  ← fig 31 (with event markers)
│   │   ├── sbas_vs_ps_scatter.png      ← fig 27
│   │   ├── viewer3d.png                ← fig 28 (PyVista screenshot)
│   │   └── folium_goldstein.html       ← interactive web map
│   └── export_manifest.json            ← sha256 hashes for every file
└── _scratch/                           ← JOBLIB_TEMP_FOLDER + TMPDIR (Step 9)
```

## 2.3 `config/parameters.yaml` — canonical schema

```yaml
project:        # name, satellite, velocity_unit, reference_date
paths:          # input + output_root + every per-step relative path

sentinel1:      # polarization, orbit_direction, relative_orbit
dates:          # start, end (inventory window)

aoi:            # source_crs, working_crs, buffer_deg, field_mapping, admin*_field
map:            # folium center/zoom, basemap URLs, styles

inventory:
  source:       # "asf"  or  "local"
  asf:          # username (env), password (env), cache_dir, n_jobs, retries, timeout
  local:        # slc_input directory
  exclude_dates:    # list of YYYY-MM-DD
  exclude_scene_ids:  # list of full scene IDs
  max_gap_days:
  preview_colormap:

bursts:         # min_coverage_pct, area_crs
dem:            # provider (GLO), product (1s), margin_deg
orbits:         # n_jobs, retries, timeout_seconds, prefer_poeorb
preprocessing:  # geocode_coarsen, keep_extracted, save_backup, align_n_jobs
sbas:           # max_temporal_baseline_days, max_perpendicular_baseline_m, min_pairs_per_date, connectivity_filter_iterations
multilook:      # wavelength_m, coarsen, psf_weight (NEW v2)
coherence:      # high_threshold, low_pair_threshold

goldstein:      # patch_size, alpha_mode, alpha_fixed
restormer:      # tile_size, tile_overlap, device, batch_size, architecture (deferred)

unwrapping:     # coherence_threshold, defomax, tile_rows/cols, overlap_*, passes
inversion:      # detrend_wavelength_m, pair_quality_limit, pair_quality_iterations, passes
velocity:       # stl_period_months, stl_seasonal_window, stl_robust, r_squared_threshold, n_jobs, output_units, passes

ps:             # multilook_wavelength_m (30), pscorrlimit (0.6), passes  (NEW v2)
comparison:     # min_correlation, scatter_xy_range  (NEW v2)
viewer3d:       # tile_zoom, opacity, color_clim  (NEW v2)
export:         # geocode_resolution_m, geojson_sampling, geojson_min_r_squared, poi_count, passes, njintout_lat/lon, events, netcdf (bool)
```

Full v2 reference values for each section live in their respective spec
documents (Step 7 `bursts:`, Step 9 `preprocessing:`, etc.).
`parameters.yaml` is **the single source of truth at runtime**; specs
document the rationale.

## 2.4 Manual exclusion list (forensic findings from v1)

These exclusions are *not* derivable from data; they came from forensic
investigation in v1 and must be reproduced verbatim in v2:

| Date | Reason | Source |
|---|---|---|
| 2025-04-02 | S1A truncated SAFE segment (total_slices=7), bursts shifted ~18 km south | Step 6 finding 2026-05-03 |
| 2025-04-14 | S1A truncated SAFE segment (total_slices=10) | idem |
| 2025-04-20 | **S1C** cross-mission scene; B⊥ +315.6 m vs S1A baseline; closest possible S1A↔S1C baseline 301 m | Step 10 finding 2026-05-04 |
| 2025-04-26 | S1A truncated SAFE segment (total_slices=13 vs regular 13/14/15) | Step 6 finding 2026-05-03 |
| 2025-10-11 | S1A B⊥ outlier −298.7 m; closest neighbour 218 m away | Step 10 finding 2026-05-04 |

Encoded in `parameters.yaml::inventory.exclude_dates`. Applied in both
Mode A (after ASF query) and Mode B (during local scan).

## 2.5 KNOWN PITFALLS — DO THIS, NOT THAT

| ❌ Don't | ✅ Do |
|---|---|
| Use raw column names `Région`, `Département`, `Arrondissement` | Apply `field_mapping` rename to ASCII slugs immediately after `read_file` |
| Assume DBF caps at 10 *characters* | DBF caps at 10 *bytes* — UTF-8 accents break it |
| Hardcode any path with `\\` or `/` | Use `pathlib.Path` and resolve relative to `paths.output_root` |
| Delete `bursts/extracted/` to save disk | **Keep it (Step 9 §9.5)** — PRM `input_file` paths reference it; deletion → silent all-NaN |
| Put scratch on C: by default | `scripts/_env._redirect_scratch_to_output_root()` sets `JOBLIB_TEMP_FOLDER` + `TMPDIR` to `<output_root>/_scratch`; **Dask stays on C: SSD** (HDD scratch caused 25× slowdown in v1) |
| Skip the manual exclude list | The 5 dates are non-derivable from data; v2 must reproduce them verbatim |
| Commit ASF credentials | env vars `ASF_USERNAME`, `ASF_PASSWORD` or a gitignored `.env`; **`.gitignore` already excludes `.env`** |
| Use `xarray.polyfit` on `datetime64[ns]` | Encode time as `days_since_first_date` (float64); polyfit nanoseconds underflows |
| Pass GeoDataFrame to `folium.GeoJson` if it has Timestamp columns | Pass `gpd.GeoDataFrame(geometry=gdf.geometry, crs=gdf.crs).__geo_interface__` |

## 2.6 Validation gates

- `config/parameters.yaml` parses with `yaml.safe_load` without error.
- All `paths.*` referenced by scripts can be resolved relative to
  `output_root`.
- `data/shapefiles/cameroon.shp` opens with `geopandas.read_file` and
  reports 360 features after `field_mapping` rename.
- `inventory.source` is one of `{"asf", "local"}`; the corresponding
  sub-block (`asf:` or `local:`) is fully populated.

---

*Next:* [Step 3 — AOI selection](spec_step3_aoi_selection.md)
