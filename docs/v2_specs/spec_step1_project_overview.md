# Spec Step 1 — Project Overview (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Source of truth:** [`docs/PROJECT_DESCRIPTION.md`](../PROJECT_DESCRIPTION.md)
**This spec:** operational restatement of §2 (scientific framing) of the
design document, sized to be read end-to-end before any subsequent spec
is opened. Numbers in the acceptance-gate table (§1.10) come from §4 + §9
of the design document.

---

## 1.1 Project identity

| Field | Value |
|---|---|
| Title | Detection of precursor surface deformation of the 2025-09-19 Njintout (Foumban, Cameroon) catastrophic landslide using Sentinel-1 SBAS-InSAR + Persistent-Scatterer interferometry |
| Author | NEGOU Jospen — PhD Engineering Research, geomatics |
| Language | Python 3.12 (Docker `pygmtsar`); Python 3.10 (host `insar-env`) |
| Tooling | Claude Code (CLI) on VS Code, Windows 10/11 |
| Repo | [`github.com/NEGOUJospen/Insar_Timeserie_v2`](https://github.com/NEGOUJospen/Insar_Timeserie_v2) |
| Predecessor | [`insar-subsidence-monitoring`](https://github.com/NEGOUJospen/insar-subsidence-monitoring) (v1) |

## 1.2 Scientific objective

Detect the precursor surface deformation of the **catastrophic
2025-09-19 Njintout landslide** (~100 houses destroyed) and characterise
its acceleration phases relative to the two smaller July & August 2025
events. The pipeline produces a 16-month LOS displacement time series
and mean velocity map over Foumban, Cameroon, on the **Cameroon
Volcanic Line**.

The geological setting is critical:

> **Decimetre-scale natural surface motion is the target signal, not noise.**
> Mask by **coherence**, never by amplitude.

## 1.3 Study area

### Administrative hierarchy

The AOI is loaded from `data/shapefiles/cameroon.shp` (EPSG:32633,
360 admin3 polygons) and selected by walking three levels:

| Level | Raw DBF column | ASCII slug used in code |
|---|---|---|
| admin1 | `Région` (7 bytes — fits) | `region` |
| admin2 | `Départeme` (10-byte truncation) | `departement` |
| admin3 | `Arrondisse` (10-byte truncation) | `arrondissement` |

The DBF format caps headers at **10 bytes** (not characters); accent
chars take 2 bytes each in UTF-8. The script applies
`gdf.rename(columns=field_mapping)` immediately after `read_file` so
downstream code never sees the truncated/accented names. See Step 3
for the full mapping rules.

### Selected AOI for v2

| Field | Value |
|---|---|
| `region` | `Ouest` |
| `departement` | `Noun` |
| `arrondissement` | `Foumban` |
| AOI bounds (WGS84) | 10.7235°E – 11.0144°E, 5.5672°N – 5.8676°N |
| AOI surface area | ~880 km² |
| Subswath buffer | 0.02° (~2 km) — for **subswath** selection only |
| Burst selection | exact AOI polygon (no buffer) |
| Working CRS for web | EPSG:4326 |
| Metric CRS for area | EPSG:32633 (UTM 33N) |

### Failure point of interest (POI)

| Field | Value |
|---|---|
| Site | **Njintout / Fepouoche** (Foumban) |
| GPS | **5.7330240949796805°N, 10.889707881643059°E** |
| Catastrophic event | 2025-09-19 (~100 houses destroyed, casualties) |
| Documented precursors | mid-July 2025 + mid-August 2025 (smaller failures) |

### Reference (stable) point — POI₀

A nearby, geologically distinct, "almost stable" reference point.
Selected empirically in Step 16 as the highest-R² pixel in the SE
quadrant of the AOI. Used in every POI/POI₀ time-series plot for
relative interpretation (matches Pechnikov POI/POI₀ pattern).

## 1.4 Time period

| Parameter | Value |
|---|---|
| Inventory window | 2024-06-02 → 2025-10-30 |
| Final stack span | **2024-06-30 → 2025-10-23** (16 months) |
| Number of dates after exclusions | **29** |
| SBAS reference (master) date | **2025-02-25** (closest to network midpoint) |
| Output velocity unit | **mm/year** primary; mm/month derived |

## 1.5 Sentinel-1 metadata

| Parameter | Value |
|---|---|
| Satellite | Sentinel-1A (S1A) |
| Mode | IW |
| Product | SLC |
| Polarisation | **VV** |
| Orbit direction | **ASCENDING** |
| Relative orbit | **59** |
| Subswaths | IW2 only (auto-detected — AOI fits inside) |

## 1.6 SLC source — dual mode

| Mode | Default? | Description |
|---|---|---|
| **A — automatic ASF download** | yes (for new AOIs) | `asf_search` query + PyGMTSAR `ASF.download()`; subswath-only ~300 MB/scene |
| **B — local archive** | yes (for v2 Foumban replication) | reads from `D:\These\Article_Yap\results\SLAVES\set1\*.zip` (37 ZIPs already on disk from v1) |

Configured by `parameters.yaml::inventory.source ∈ {"asf", "local"}`.
Full schema in §10 of `PROJECT_DESCRIPTION.md`. **For NEGOU's primary
thesis run, Mode B is recommended** for byte-for-byte v1 reproducibility.

## 1.7 Methodology — dual A/B with B deferred

| Pass | Filter | Status in v2 |
|---|---|---|
| **A — baseline** | classical Goldstein adaptive (Chi 2021) | will be re-run |
| **B — innovation** | Restormer Transformer (Zamir 2022) | deferred (~261 h CPU; see [`docs/RESTORMER_DEFERRED.md`](../RESTORMER_DEFERRED.md)) |

`config/parameters.yaml::passes` defaults to `["goldstein"]`.

### Dual-resolution pipeline

The v2 pipeline runs **two analyses** sequentially over the same SLC stack:

1. **SBAS** — multi-look at 200 m wavelength, coarsen (1, 4), output ≈ 50 m posting; SNAPHU 2D unwrapping at γ ≥ 0.080.
2. **PS (Persistent Scatterer)** — single-look at 30 m wavelength, no coarsen, output ≈ 14 m posting; 1D temporal unwrapping (`sbas.unwrap1d`); high-coherence mask γ ≥ 0.6.

The PS analysis re-uses the SBAS-derived trend as the long-wavelength
backbone, then refines the high-frequency detail at native resolution.
Final cross-comparison (SBAS-vs-PS scatter) is the central scientific
validation.

## 1.8 Expected v2 outputs (Foumban / Goldstein)

The complete output catalogue (7 data products + 27 figures + v1
additions) is in §11 of `PROJECT_DESCRIPTION.md`. Headline summary:

| Category | Files |
|---|---|
| **GeoTIFFs (SBAS+PS)** | `psfunction.tif`, `velocity_goldstein.tif`, `velocity_ps_goldstein.tif`, `r_squared_goldstein.tif`, `velocity_stl_goldstein.tif`, mm/month variants |
| **GeoJSONs** | `velocity_goldstein.json`, `velocity_ps_goldstein.json` |
| **VTKs** | `velocity_goldstein.vtk`, `velocity_ps_goldstein.vtk` |
| **NetCDFs** | `velocity_goldstein.nc`, `displacement_goldstein.nc`, optional `psfunction.nc` |
| **Folium HTML** | `folium_goldstein.html` |
| **PNGs** | 27 figures replicating the Pechnikov set + 4 v1 article figures |
| **Manifest** | `results/export_manifest.json` (sha256 hashes) |

## 1.9 Pipeline architecture summary

```
INPUT
  ├── data/shapefiles/cameroon.shp                (admin levels)
  └── (Mode A) ASF Vertex query              ┐
      (Mode B) D:/.../SLAVES/set1/*.zip       │ → SLC stack
                                              │
STEP 1   Project overview (this spec)         ┘
STEP 2   Data inventory schema + paths
STEP 3   AOI selection                        → aoi_selected.geojson
STEP 4   ASF query (Mode A)                   → inventory/asf_query.csv
STEP 5   ASF download (Mode A)                → DATADIR/*.zip (subswath-only)
STEP 6   Scene-level inventory                → inventory/slc_inventory.csv
STEP 7   Burst selection                      → bursts/burst_selection.csv
STEP 8   DEM (GLO-30) + orbits (POEORB)       → dem/dem_*.nc
STEP 9   Stack preprocessing (reframe + align + geocode)
STEP 10  SBAS pair network                    → 145 pairs
STEP 11  PSF computation                      → interferograms/psf/psfunction.nc
STEP 12  Multi-look + Goldstein (Pass A)
STEP 13  Restormer (Pass B) — DEFERRED
STEP 14  SNAPHU unwrapping (γ ≥ 0.080)        → unwrapped/goldstein/*.nc
STEP 15  Detrend + LSQ inversion              → displacement/goldstein/*.nc
STEP 16  Pair-quality filter + STL + linear velocity
STEP 17  PS analysis (single-look)            → velocity_ps/goldstein/*.nc
STEP 18  SBAS vs PS cross-comparison
STEP 19  Geocoded export + 3D viewer
STEP 20  Validation + run_pipeline.py orchestration

OUTPUT
  └── results/goldstein/
        ├── velocity_goldstein.tif (50 m posting)
        ├── velocity_ps_goldstein.tif (14 m posting)
        ├── velocity_goldstein.vtk + velocity_ps_goldstein.vtk
        ├── 27 figures + 4 article figures
        └── export_manifest.json
```

## 1.10 Headline numbers v2 must reproduce (acceptance gates)

| Metric | Expected | Tolerance |
|---|---|---|
| Final number of dates | 29 | exact |
| Final number of pairs | 145 | ±2 |
| SNAPHU coverage at γ ≥ 0.080 | 70.4 % | ±2 pp |
| Connected components | 4 | exact |
| Goldstein wall-clock | ≈ 34 min (queue=4) | informational |
| Inversion checkpoint size | ~5.7 GB | informational |
| Njintout linear LOS velocity | **+5.85 mm yr⁻¹** | ±0.18 (±3 %) |
| Njintout cumulative LOS displacement | **+8.57 mm** | ±0.26 |
| Njintout R² (linear) | 0.35 | ±0.05 |
| Goldstein POIs (4 high-R² quadrant pixels) | −28 to −51 mm yr⁻¹ | each ±2 |
| GeoJSON points exported (R² ≥ 0.3) | ≈ 4 100 | ±100 |
| Total Step 19 output size (Pass A) | ≈ 96 MB + VTKs | informational |

PS-extension acceptance:
- ≥ 1 000 high-coherence pixels in `velocity_ps_goldstein.tif`
- PS velocity at Njintout agrees in **sign** with SBAS
- Pearson correlation between SBAS and PS velocity ≥ **0.7** over all
  common AOI pixels (§9.3 of `PROJECT_DESCRIPTION.md`)

## 1.11 Hardware ceilings (this workstation)

| Resource | Value |
|---|---|
| OS | Windows 10/11 + WSL2 (memory bumped 11.6 → 13.65 GiB via `.wslconfig`) |
| CPU | 8 logical cores |
| GPU | none |
| Disk C: | ~57 GB free → Docker vhdx + Dask scratch |
| Disk D: | ~232 GB free → all `output_root` + JOBLIB scratch |

The v2 pipeline must respect these ceilings — every step that exceeds
13.65 GiB resident memory has been re-engineered (see Steps 12, 15, 17).

## 1.12 Reproducibility contract

- All parameters in `config/parameters.yaml`; never hard-coded.
- Output paths declared in `parameters.yaml::paths` and resolved
  relative to `output_root` for portability.
- Every output file is hashed (sha256, 16-byte truncation) into
  `results/export_manifest.json`.
- `.done` markers under each step's `log/` directory make every heavy
  stage resumable.
- The 20 v2 specs in `docs/v2_specs/` plus
  `docs/PROJECT_DESCRIPTION.md` are the single source of truth.

---

*Next:* [Step 2 — Data inventory & directory structure](spec_step2_data_inventory.md)
