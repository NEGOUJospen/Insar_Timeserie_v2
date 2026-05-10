# Project Description — Insar_Timeserie_v2

**Author:** NEGOU Jospen — PhD Engineering Research, geomatics
**Status:** design document (pre-implementation)
**Date:** 2026-05-10 (revision 2 — adds automatic ASF download + exact Gastein output set)

---

## 1. Purpose of this document

This is the **single design document** for the v2 InSAR pipeline. It
synthesises three sources:

1. The **first-iteration implementation** in the predecessor repo
   [`insar-subsidence-monitoring`](https://github.com/NEGOUJospen/insar-subsidence-monitoring),
   which produced reproducible results but accumulated technical debt
   during discovery (upstream-library bugs, platform-specific quirks,
   parameter values empirically tuned to the tropical AOI).
2. The **PyGMTSAR Gastein Valley reference notebook** (Pechnikov 2023),
   which adds two analysis layers and one visualisation layer not present
   in v1: **single-look Persistent-Scatterer (PS) analysis**, **SBAS-vs-PS
   cross-comparison**, and **3D PyVista visualisation** with DEM-draped
   satellite imagery — plus an **automatic SLC download** flow from
   Alaska Satellite Facility based on shapefile intersection.
3. The **scientific question** that drives both versions: detection and
   characterisation of the precursor surface deformation of the
   **catastrophic landslide of 2025-09-19 at Njintout (Foumban
   arrondissement, Cameroon)** — ~100 houses destroyed, with two smaller
   precursor failures in July and August 2025.

The document is structured as: scientific framing (§2), reference
workflow walkthrough (§3 — including the exact output catalogue), v1
results recap (§4), v2 additions (§5 — including the automatic ASF
download), parameter-by-parameter delta table v1 → v2 (§6), step-by-step
adaptation plan for Foumban (§7), implementation roadmap (§8), acceptance
gates (§9), data acquisition mode (§10 — full ASF spec), output
specification (§11 — every file + figure required), references (§12).

---

## 2. Scientific framing

### 2.1 Study area

| Field | Value |
|---|---|
| Country | Cameroon |
| Region (admin1) | Ouest |
| Department (admin2) | Noun |
| Arrondissement (admin3) | **Foumban** |
| Bounding box (WGS84) | 10.7235°E – 11.0144°E, 5.5672°N – 5.8676°N |
| Geological setting | Central **Cameroon Volcanic Line** (CVL); basaltic / trachytic substrates with 5–15 m thick lateritic regoliths |
| Topographic relief | 1100–1500 m a.s.l.; locally steep at Njintout (slope > 30°, east-facing) |
| Climate | Tropical highland; April–October wet season, peak precipitation August–September |

### 2.2 Failure point of interest (POI)

| Field | Value |
|---|---|
| Site | Njintout / Fepouoche |
| GPS | **5.7330240949796805°N, 10.889707881643059°E** |
| Catastrophic event | 2025-09-19 (~100 houses destroyed, multiple casualties) |
| Documented precursors | mid-July 2025 (small failure) and mid-August 2025 (small failure) |

### 2.3 Reference (stable) point — POI₀

A nearby, geologically distinct, "almost stable" point is used as the
*relative reference* against which the failure-point time series is
compared. This pattern is taken from the Pechnikov Gastein notebook
where two GPS points are used together for every plot. The exact
location of POI₀ is to be selected empirically in Step 14 of the
pipeline as the highest-R² pixel in a quadrant geologically distinct
from Njintout (e.g. SE quadrant on stable laterite cap).

### 2.4 Sentinel-1 stack — *configurable source*

| Parameter | Value |
|---|---|
| Mission | Sentinel-1A (S1A) |
| Mode | IW (Interferometric Wide swath) |
| Product | SLC (Single Look Complex) |
| Polarisation | VV |
| Orbit direction | **ASCENDING**, relative orbit 59 |
| Subswaths | IW2 only (auto-detected against AOI; AOI fits inside) |
| **SLC source — Mode A (default)** | **Automatic download from ASF Vertex** based on AOI ⨯ time-window ⨯ orbit ⨯ polarisation intersection (see §10.1) |
| **SLC source — Mode B (legacy)** | **Local archive** at `D:\These\Article_Yap\results\SLAVES\set1` (37 ZIPs already on disk from v1) |
| Inventory window | 2024-06-02 → 2025-10-30 |
| Final usable stack | **2024-06-30 → 2025-10-23, 29 dates** (after 5 manual exclusions, see §6) |
| Reference (master) date | **2025-02-25** (closest scene to network midpoint) |

### 2.5 Methodological framework — dual A/B with **B deferred**

| Pass | Filter | Status in v2 |
|---|---|---|
| **A — baseline** | classical Goldstein adaptive (Chi 2021) | will be re-run |
| **B — innovation** | Restormer Transformer (Zamir 2022) | deferred (~261 h CPU runtime; see [`docs/RESTORMER_DEFERRED.md`](RESTORMER_DEFERRED.md)) |

All downstream steps accept a `passes:` list in
`config/parameters.yaml`; v2 default = `["goldstein"]`.

---

## 3. Reference workflow — Pechnikov Gastein notebook

The Gastein Valley reference notebook (Alexey Pechnikov, PyGMTSAR
author, 2023, 28 Sentinel-1 IW SLC scenes over 47.24°N / 13.18°E,
descending track, 2-year window) implements a **dual-resolution
pipeline** that we adopt as the structural template for v2.

### 3.1 Twelve stages of the reference notebook

| # | Stage | Cells | What happens |
|---|---|---|---|
| 1 | Environment | 0–17 | install GMTSAR + PyGMTSAR + visualisation libraries |
| 2 | Configuration | 18–25 | scenes list, AOI polygon, buffer 0.02°, **POI + POI₀** points |
| 3 | ASF download | 27–29 | **`asf.download(DATADIR, SCENES, SUBSWATH)`** — download just the IW2 subswath of each scene |
| 4 | Dask cluster | 31 | local distributed scheduler |
| 5 | Stack init | 32–50 | scan SLCs, set reference, reframe + crop to AOI, download SRTM-1 DEM, TOPS coregistration, geocoding lookup |
| 6 | SBAS network | 56 | `sbas_pairs(days=300, meters=200)`, connectivity filter, manual outlier exclusion |
| 7 | **Persistent-Scatterer Function (PSF)** | 58–62 | `compute_ps(dates)` → `psf = average / (2 × deviation)`; PSF used downstream as a per-pixel stability weight |
| 8 | **Multi-look SBAS analysis** | 63–94 | wavelength-200 m / coarsen-(1,4) Gaussian + PSF-weighted multi-look; phase difference; SNAPHU 2D unwrapping at γ ≥ 0.125; 10 km Gaussian detrend; per-pair stddev quality filter; coherence-weighted lstsq inversion to LOS displacement; STL decomposition; linear velocity (mm/yr) |
| 9 | **Single-look PS analysis** | 101–124 | wavelength-30 m PSF-weighted multi-look; **1D temporal unwrapping** (`sbas.unwrap1d`) instead of SNAPHU; reuses SBAS trend as long-wavelength backbone; `PSCORRLIMIT = 0.6`; lstsq inversion + STL + velocity at native ~14 m posting |
| 10 | **SBAS vs PS cross-comparison** | 125–127 | scatter plot of (geocoded, AOI-clipped) SBAS velocity vs PS velocity over every common pixel, with 1:1 reference line — central scientific validation |
| 11 | **3D PyVista viewer** | 128–132 | DEM + RGB satellite tiles + velocity layer merged into a VTK structured grid; PyVista Plotter renders SBAS and PS panels stacked vertically |
| 12 | Export | 133–137 | GeoTIFF (psfunction, velocity_sbas, velocity_ps), GeoJSON (point clouds with `velocity` attribute), VTK (3D viewer files), optional NetCDF |

### 3.2 Key parameter values — Gastein reference

| Parameter | Value | Why this value |
|---|---|---|
| Buffer | 0.02° (~2 km) | margin for sub-swath selection; same as v1 |
| Subswath | IW2 (single) | AOI fits in one |
| Multilook wavelength (SBAS) | **200 m** | suppresses speckle; preserves sub-100-m subsidence patterns |
| Multilook coarsen (SBAS) | **(1, 4)** | [azimuth, range] decimation; output ~50 m posting |
| Multilook wavelength (PS) | **30 m** | native S1 single-look resolution |
| **PSF weighting** in multilook | **YES** | `weight=psfunction` — stable scatterers contribute more to multi-look pixels |
| Coherence threshold (SBAS) | **0.125** | literature default; alpine coherence is high |
| Coherence threshold (PS) | **0.6** | sparse high-quality pixel mask |
| Detrend wavelength (Gaussian) | **10 km** | atmospheric / orbital-trend removal |
| Pair quality filter | `sbas_pairs_covering(pairs, 'stddev', 2)` | best 2 pairs per date by per-pair spatial stddev of detrended phase |
| STL decomposition period | 12 months | annual cycle |
| Velocity formula | `(stl.trend[-1] - stl.trend[0]) / years` | endpoint slope (we will use OLS instead — see §6) |

### 3.3 Output products of the Gastein notebook (verbatim)

The complete v2 deliverable is to **reproduce every output the notebook
generates**, with paths adapted to our repo layout. See §11 for the
full list and acceptance criteria; the headline summary is:

| Category | Count | Examples |
|---|---|---|
| **GeoTIFFs (3)** | 3 | `psfunction.tif`, `velocity_sbas.tif`, `velocity_ps.tif` |
| **GeoJSONs (2)** | 2 | `velocity_sbas.json`, `velocity_ps.json` (point cloud, `velocity` attribute) |
| **VTK (2)** | 2 | `velocity_sbas.vtk`, `velocity_ps.vtk` (DEM-draped 3D structured grid) |
| **PNG figures** | 27 | scene location (×2), DEM frame, PSF map, baseline graph (×2), multi-look phase / correlation grids, SNAPHU stack correlation, SBAS unwrap / conncomp / trend / phase-trend grids, pair-quality scatter, best-SBAS phase-trend / conncomp grids, SBAS displacement grid, SBAS velocity STL (2-panel ra/ll), SBAS POI/POI₀ time series, PS phase / correlation / phase-corr≥0.5 grids, PS stack correlation, PS displacement grid, PS velocity STL (2-panel), PS POI/POI₀ time series, SBAS vs PS scatter, 3D PyVista viewer (2-panel) |
| **Optional NetCDF** | 3 (commented out) | `psfunction.nc`, `velocity_sbas.nc`, `velocity_ps.nc` |

---

## 4. v1 implementation — what is already proven

The v1 pipeline executed end-to-end (Steps 1–15) and produced
reproducible results, summarised here as the **acceptance baseline** for
v2. Details and source code: [`insar-subsidence-monitoring`](https://github.com/NEGOUJospen/insar-subsidence-monitoring).

### 4.1 v1 stack and connectivity

| Metric | Value |
|---|---|
| Inventoried scenes | 37 ZIPs (already-on-disk ESA archives) |
| Manually excluded dates | 5 (truncated SAFEs 2025-04-02/14/26, S1C 2025-04-20, B⊥ outlier 2025-10-11) |
| Final stack | 29 dates (2024-06-30 → 2025-10-23, 16 months) |
| SBAS pairs | 145 |
| Goldstein wall-clock | ≈ 34 min (queue=4) |
| SNAPHU coverage at γ ≥ 0.080 | **70.4 %** (4 connected components) |
| Inversion checkpoint size | ~5.7 GB |

### 4.2 Headline scientific result (v1)

| Quantity at Njintout (5.7330°N, 10.8897°E) | Value |
|---|---|
| Linear LOS velocity | **+5.85 mm yr⁻¹** (R² = 0.35) |
| Cumulative LOS displacement | **+8.57 mm** over 16 months |
| Pre-July 2025 mean rate | ≈ +1.7 mm yr⁻¹ |
| July–October 2025 mean rate | ≈ +5.8 mm yr⁻¹ |
| Pre-failure acceleration factor | **≈ 3.4×** in the 3 months before 2025-09-19 |

### 4.3 Regional context (v1)

Four high-R² reference points distributed across the AOI quadrants
(R² ≥ 0.94 each) define a coherent regional **subsidence** signal of
**−28 to −51 mm yr⁻¹** on the central Cameroon Volcanic Line.

The **Njintout signal diverges in sign and quality** from this regional
context (positive vs negative, R² 0.35 vs > 0.94), which is the central
empirical observation of the article in preparation.

These numbers are the **baseline acceptance gates** for v2 — the v2
SBAS pipeline must reproduce them to within ±3 % (small numerical drift
from joblib worker scheduling is acceptable).

---

## 5. v2 additions — what is new

The v2 pipeline preserves the v1 SBAS workflow but adds **five** layers
borrowed from the Pechnikov reference notebook:

### 5.1 PSF-weighted multi-look (small change, big effect)

The v1 `multilooking()` calls did not pass `weight=psfunction`. The
Pechnikov pattern weighs each contributing pixel by its PSF
(amplitude-stability score), so stable scatterers contribute more to
the multi-looked pixel value. Expected effect on Foumban: sharper
velocities over built-up surfaces and exposed bedrock without
substantially changing decorrelated vegetated areas.

### 5.2 Single-look Persistent-Scatterer (PS) analysis

A second analysis pass at native S1 resolution (~14 m posting,
wavelength 30 m). It re-uses the SBAS-derived trend as the
long-wavelength backbone, applies **1D temporal unwrapping**
(`sbas.unwrap1d`) instead of SNAPHU's 2D spatial unwrapping (much
faster on a high-resolution grid), and yields a *sparse but precise*
velocity point cloud over high-coherence pixels (γ ≥ 0.6).

For Foumban specifically, PS is expected to be useful at:
- the Njintout failure scarp itself (exposed bedrock or building debris
  post-failure should produce high-coherence pixels at ~14 m posting,
  better resolving the 10–50 m wide failure zone);
- the four high-R² regional reference points (refining their velocity
  estimates from ~50 m to ~14 m posting).

### 5.3 SBAS vs PS cross-comparison

A scatter plot of (AOI-clipped, geocoded) SBAS velocity vs PS velocity
over every common pixel, with a 1:1 reference line. Two-method
agreement is the **central scientific validation** for the v2 article:
> "We detected +5.85 mm yr⁻¹ at the SBAS scale (γ ≥ 0.080, 70 %
> coverage) and +X.XX mm yr⁻¹ at the PS scale (γ ≥ 0.6, sparse
> coverage), with cross-method correlation r = Y."

### 5.4 3D PyVista viewer

DEM-draped satellite imagery (XYZ tile download) merged with the
velocity layer into a VTK structured grid. Two-panel stacked plotter
renders SBAS and PS together. Output `.vtk` files open in ParaView /
Blender; the inline notebook panel allows interactive rotate / zoom /
opacity adjustment for figures and supplementary material.

For the article, this enables:
- **Figure 1** — a 3D location map (CVL → Foumban → Njintout zoom) with
  velocity overlay, much more compelling than 2D plots;
- **Figure 5** — a Njintout zoom panel showing the failure scarp on the
  east-facing slope with velocity vectors superimposed on terrain;
- **supplementary `.vtk` files** for reviewers and reproducibility.

### 5.5 Automatic SLC discovery + download from shapefile (NEW)

v1 assumed SLCs were already on disk at
`D:\These\Article_Yap\results\SLAVES\set1`. v2 adds an **automatic
acquisition flow** that, given only the input shapefile + admin
selection + date window, queries ASF Vertex for matching Sentinel-1 IW
SLC products, filters them, and downloads only the relevant subswath:

```
Input: cameroon.shp + region/department/arrondissement + date range
   ↓
[1] AOI polygon (Step 3 — same as v1)
   ↓
[2] ASF query   (asf_search): bbox-intersect S1 IW SLC products
                 + filter by orbit direction (ASCENDING)
                 + filter by polarisation (VV)
                 + filter by relative orbit (59 — auto-detected if
                                              not specified)
                 + filter by date window
   ↓
[3] Scene list  (CSV, with footprints, baselines, slice numbers)
   ↓
[4] ASF download  (PyGMTSAR ASF helper):
                  per-scene, fetch ONLY the requested subswath +
                  annotation + orbit; skip rest of SAFE
   ↓
Output: SLC ZIPs in DATADIR (~300 MB / scene instead of ~8 GB)
```

The v1 manual-exclusion logic (5 Cameroon dates) carries over: after
the ASF query, the same `inventory.exclude_dates` mechanism strips out
the 5 known-bad dates. The v2 retains the option to **fall back to a
local archive** for users who have already downloaded the data (Mode B
in §10). See §10 for the full schema and acceptance criteria.

---

## 6. Parameter delta v1 → v2

Direct comparison, with the v2 default justified per row.

| Aspect | v1 | Pechnikov | **v2 default** | Justification |
|---|---|---|---|---|
| **SLC acquisition** | local files only (`D:/.../set1`) | `asf.download(DATADIR, SCENES, SUBSWATH)` | **dual: ASF query+download (default), local-archive (override)** | new requirement; matches Pechnikov + adds shapefile-based query |
| Inventory schema | manual `inventory.csv` from filesystem scan | none (hardcoded list) | **CSV from ASF query OR filesystem scan** | reproducibility |
| `compute_geocode` coarsen | 12 | 1 | **12** | 13.65 GiB RAM ceiling; Foumban AOI ~700 km² |
| SBAS network | days=60, meters=150 | days=300, meters=200 | **days=60, meters=150** | tropical decorrelation faster than alpine |
| `sbas_pairs_limit` | limit=2, iterations=3 | limit=3, iterations=2 | **limit=2, iterations=3** | preserve smaller stack |
| Manual date exclusions | 5 (2025-04-02/14/20/26 + 2025-10-11) | 1 (2023-01-18) | **same 5 as v1** | non-derivable forensic findings |
| Multilook wavelength SBAS | 200 m | 200 m | **200 m** | identical |
| Multilook coarsen SBAS | (1, 4) | (1, 4) | **(1, 4)** | identical |
| **PSF weighting** in multilook | **NO** | **YES** | **YES** ← change | sharpens velocities at built-up / bedrock pixels |
| `compute_ps` | manual workaround (NaN bug) | works | **first attempt `compute_ps` then fall back to manual** | re-test; if PyGMTSAR is fixed in current version, drop the manual path |
| SNAPHU coherence threshold | **0.080** | 0.125 | **0.080** | tropical Foumban tuning (γ̄ ≈ 0.17); 0.125 → 30.9 % coverage, 0.080 → 70.4 % |
| SNAPHU tile rows × cols | 1 × 4 | not set | **1 × 4** | v1 default kept |
| Detrend method | scipy.gaussian_filter | sbas.gaussian | **scipy.gaussian_filter** | sbas.gaussian's Dask `map_overlap` fails when depth > chunks on our stack size |
| Detrend wavelength | 10 km | 10 km | **10 km** | identical |
| Pair-quality filter | `pair_quality_limit=2, iterations=2` | `sbas_pairs_covering('stddev', 2)` + `sbas_pairs_limit(limit=2, iterations=2)` | **same as Pechnikov** | the explicit `sbas_pairs_covering` API is cleaner |
| LSQ inversion | sbas.lstsq w/ disk-backed Dask DataArray + ref/rep aux coords | sbas.lstsq | **v1 wrappers** | needed for memory; Pechnikov's call may also fail at our stack size |
| STL implementation | per-pixel joblib `STL(period=12, robust=True, n_jobs=8)` | `sbas.stl(disp)` | **v1 (per-pixel joblib)** | parallel control; v1 path works |
| STL period | 12 | 12 | **12** | annual cycle |
| Velocity formula | NaN-aware closed-form OLS on days-since-first-date | `(trend[-1] - trend[0]) / years` | **OLS** ← keep v1 | gives R²; less sensitive to endpoint noise |
| Time encoding | days-since-first-date (float64) | datetime64 | **days-since-first** | xarray.polyfit on datetime64[ns] underflows |
| h5netcdf bool attrs | cast bool→int | n/a | **cast to int** ← keep v1 | h5netcdf rejects bool dtype |
| Geocoded export | scipy.griddata bypass | sbas.ra2ll | **first attempt sbas.ra2ll, fall back to scipy.griddata** | re-test ra2ll; the resolution-assertion bug may be fixed |
| Folium HTML output | YES | NO | **YES** ← keep v1 | interactive web map for stakeholders |
| **VTK 3D output** | NO | YES | **YES** ← new | 3D viewer for article figures + supplementary |
| **PS layer** | NO | YES | **YES** ← new | dual-resolution validation |
| **SBAS vs PS scatter** | NO | YES | **YES** ← new | central scientific validation |
| `keep_extracted` | true | n/a | **true** ← keep v1 | PRM `input_file` paths reference `bursts/extracted/`; deleting it produces silent NaN |
| Scratch redirect | JOBLIB_TEMP_FOLDER + TMPDIR → D: | n/a | **same** ← keep v1 | C: SSD vhdx fills otherwise |
| Dask scratch | C: SSD (NOT D:) | n/a | **C:** ← keep v1 | D: HDD scratch → 25× slowdown |
| WSL memory | 13.65 GiB | n/a (Colab) | **13.65 GiB** ← keep v1 | platform constraint |
| Docker workflow | `docker exec pygmtsar python …` | Colab Linux | **Docker on Windows** ← keep v1 | GMTSAR C/Fortran tools |
| `MSYS_NO_PATHCONV=1` | required for `docker exec /repo/...` | n/a | **same** ← keep v1 | Git Bash mangles `/repo/` paths otherwise |

---

## 7. Foumban-specific adaptation — 20-step v2 plan

The Pechnikov 12-stage workflow, expanded with the v1 specs that
already work and the new ASF-download front-end, re-numbered for v2
to match the on-disk spec files:

| v2 Step | Stage | Inputs → Outputs | Key parameter |
|---|---|---|---|
| 0 | Environment | Docker container `pygmtsar` (running 24/7); Anaconda `insar-env` on host | `MSYS_NO_PATHCONV=1` for `docker exec` |
| 1 | Project overview | this document; `config/parameters.yaml` schema | — |
| 2 | Data inventory schema + paths | YAML schema, paths, manual exclusions | 5 dates excluded |
| 3 | AOI selection | `cameroon.shp` → `aoi/aoi_selected.geojson` | Ouest → Noun → Foumban |
| **4** | **ASF query (NEW)** | `aoi_selected.geojson` + dates + orbit + polarisation → `inventory/asf_query.csv` (scene-list with footprints, B⊥, slice number) | `asf_search` python package; filters in §10.1 |
| **5** | **ASF download (NEW)** | `inventory/asf_query.csv` → SLC ZIPs in `DATADIR` (subswath-only) | `pygmtsar.ASF.download(DATADIR, SCENES, SUBSWATH)`; ~300 MB/scene |
| 6 | Scene-level inventory | scan `DATADIR/*.zip` → `inventory/slc_inventory.csv` (incl. exclusions applied) | 33 dates after exclusions |
| 7 | Burst selection | scenes + AOI → `bursts/burst_selection.csv` | IW2 only, 3 bursts/scene |
| 8 | DEM + orbits | Copernicus GLO-30 + POEORB (insar.dev mirror) | margin 0.10° |
| 9 | Stack preprocessing | reframe + align + geocode | `coarsen=12`; `keep_extracted: true` |
| 10 | SBAS pair network | `sbas_pairs(days=60, meters=150)` + `sbas_pairs_limit(limit=2, iterations=3)` | 145 pairs expected |
| 11 | **PSF computation** | `compute_ps(dates)` → `psf = avg/(2σ)` | first attempt PyGMTSAR; fall back to `compute_psf_manual.py` if NaN bug recurs |
| 12 | **Multi-look + Goldstein (Pass A)** | `multilooking(wavelength=200, coarsen=(1,4), weight=psfunction)`; phasediff; correlation; interferogram; `goldstein(patch_size=16)` | **PSF-weighted** ← new vs v1 |
| 13 | Restormer filter (Pass B) | DEFERRED — see `RESTORMER_DEFERRED.md` | — |
| 14 | SNAPHU unwrapping (SBAS) | `unwrap_snaphu(intf.where(corr_stack ≥ 0.080), corr, conncomp=True)` | **γ ≥ 0.080** ← v1 tuning |
| 15 | Detrend + LSQ inversion | scipy.gaussian_filter (10 km); per-pair stddev INSIDE detrend loop; lazy disk-backed Dask DataArray; ref/rep aux coords on stack subset; `sbas.lstsq` | checkpoint at `_checkpoint_detrended.nc` (~5.7 GB) |
| 16 | Pair-quality filter + STL + linear velocity (SBAS) | `sbas_pairs_covering(pairs, 'stddev', 2)` + `sbas_pairs_limit(limit=2, iterations=2)`; per-pixel joblib STL(period=12, robust=True, n_jobs=8); NaN-aware closed-form OLS for slope + R² | velocity at SBAS scale (~50 m posting) |
| 17 | **PS analysis** ← new | `multilooking(wavelength=30, weight=psfunction)`; `unwrap1d` with `PSCORRLIMIT=0.6`; lstsq + STL + velocity at ~14 m posting | reuses Step 15 trend as backbone |
| 18 | **SBAS vs PS cross-comparison** ← new | scatter plot, 1:1 line, Pearson correlation, per-pixel difference statistics over AOI | central scientific validation |
| 19 | **Geocoded export + 3D viewer** ← partly new | first attempt `sbas.ra2ll`, fall back to scipy.griddata; AOI-clip via rioxarray; **GeoTIFF + GeoJSON + NetCDF (optional) + Folium HTML + VTK + PyVista 3D viewer** + sha256 manifest; **27 figures from §11** | exact Gastein output set |
| 20 | Validation + orchestration | Njintout time series across SBAS + PS with three event markers (mid-Jul / mid-Aug / 2025-09-19); `run_pipeline.py` driving everything end-to-end with `.done` markers | acceptance gates per §9 |

---

## 8. Implementation roadmap

### 8.1 Phases

| Phase | v2 steps | Goal |
|---|---|---|
| 1 — Environment + AOI | 0–3 | Docker, conda, AOI selection |
| 2 — Data acquisition | 4–6 | ASF query + download + inventory |
| 3 — Stack preprocessing | 7–9 | bursts + DEM + orbits + reframe + align + geocode |
| 4 — Interferogram core | 10–12 | SBAS pairs + PSF + multi-look + Goldstein |
| 5 — Time-series analysis | 14–16 | unwrap + invert + velocity at SBAS scale |
| 6 — PS extension | 17 | single-look PS analysis |
| 7 — Validation + visualisation | 18–19 | SBAS-vs-PS scatter, 3D viewer, geocoded export |
| 8 — Orchestration | 20 | end-to-end `run_pipeline.py` |

### 8.2 One spec at a time

Each step gets a dedicated `docs/v2_specs/spec_step{N}_{name}.md` written
end-to-end before any code is committed for that step. The spec
includes:

1. **Purpose & inputs/outputs** — file paths, formats, expected sizes
2. **Authoritative parameters** — values from §6 of this document
3. **Algorithm sketch** — pseudo-code or method-call sequence
4. **Known pitfalls** — every workaround / quirk discovered in v1
5. **Validation gates** — what success looks like quantitatively
6. **Notebook conventions** — autoreload, kernel restart after refactor

Implementation begins only after the user (NEGOU) has read the spec and
confirmed the 3–5 line summary.

### 8.3 Repository layout (target)

```
Insar_Timeserie_v2/
├── README.md                                  ← project overview + roadmap
├── docs/
│   ├── PROJECT_DESCRIPTION.md                 ← THIS document
│   ├── RESTORMER_DEFERRED.md                  ← from v1
│   ├── v2_specs/
│   │   ├── claude_code_master_prompt.md
│   │   ├── spec_step1_project_overview.md
│   │   ├── spec_step2_data_inventory.md
│   │   ├── spec_step3_aoi_selection.md
│   │   ├── spec_step4_asf_query.md            ← new
│   │   ├── spec_step5_asf_download.md         ← new
│   │   ├── ...
│   │   └── spec_step20_orchestration.md
│   └── article/                               ← from v1, refined for v2 results
├── config/
│   └── parameters.yaml                        ← single source of truth at runtime
├── scripts/
│   ├── _env.py                                ← scratch redirect, config loader
│   ├── aoi_selection.py
│   ├── asf_query.py                           ← new for v2
│   ├── asf_download.py                        ← new for v2
│   ├── data_inventory.py
│   ├── ...
│   ├── ps_analysis.py                         ← new for v2
│   ├── sbas_vs_ps.py                          ← new for v2
│   ├── viewer3d.py                            ← new for v2
│   └── run_pipeline.py
├── notebooks/
│   ├── 01_aoi_selection.ipynb
│   ├── ...
│   └── 20_orchestration.ipynb
├── models/                                    ← gitignored (Restormer .pth)
└── .gitignore
```

---

## 9. Acceptance gates

The v2 pipeline is considered correct if and only if it reproduces the
v1 SBAS results within a small tolerance, **produces every output file
and figure listed in §11**, and additionally produces the PS extension
+ SBAS-vs-PS comparison + 3D viewer.

### 9.1 SBAS reproduction (must match v1 within ±3 %)

| Quantity | Expected | Tolerance |
|---|---|---|
| Final number of dates | 29 | exact |
| Final number of pairs | 145 | ±2 |
| SNAPHU coverage at γ ≥ 0.080 | 70.4 % | ±2 pp |
| Connected components | 4 | exact |
| Njintout linear LOS velocity | +5.85 mm yr⁻¹ | ±0.18 (±3 %) |
| Njintout cumulative LOS displacement | +8.57 mm | ±0.26 |
| Njintout R² (linear) | 0.35 | ±0.05 |
| Goldstein POIs (4 quadrant high-R²) | −28 to −51 mm yr⁻¹ | each within ±2 mm yr⁻¹ |

### 9.2 ASF download acceptance

- ASF query over AOI + date window + orbit + polarisation returns
  ≥ 33 scenes (after manual exclusions). Initial expected raw count is
  ≈ 38 scenes (one acquisition every 12 days over 16 months) minus
  pre-existing 5 manual exclusions.
- Downloaded subswath SLCs are valid Sentinel-1 SAFE archives (verified
  by ESA's `safetools` or by attempting `S1.scan_slc(DATADIR)`).
- Per-scene download size is ≈ 300 MB (subswath-only) instead of ~8 GB
  (full SAFE).
- Downloads are resumable: `.done` markers per scene mean re-running
  Step 5 skips already-downloaded files.

### 9.3 PS-extension acceptance

- PS run completes with `PSCORRLIMIT = 0.6` and produces a **non-empty**
  velocity point cloud (≥ 1000 pixels) over the AOI.
- PS velocity at Njintout (nearest-pixel value) **agrees in sign** with
  SBAS velocity at the same location.
- SBAS vs PS scatter plot Pearson correlation **r ≥ 0.7** over all
  common AOI pixels with both estimates finite.

### 9.4 Output completeness — exact Gastein set (see §11)

- All **3 GeoTIFFs** present and openable in QGIS without error.
- All **2 GeoJSONs** present and pass RFC 7946 validation.
- All **2 VTK** files present and openable in ParaView.
- All **27 PNG figures** rendered to disk at the spec resolution.
- (Optional) NetCDF outputs available via a config flag.

### 9.5 Reproducibility

- All parameters in `config/parameters.yaml`; never hard-coded.
- Every output file hashed (sha256 short) into
  `results/export_manifest.json`.
- `.done` markers under each step's `log/` directory make the pipeline
  fully resumable.
- The 20 v2 specs in `docs/v2_specs/` are the single source of truth
  for parameter values and validation criteria; if they conflict with
  the runtime, the spec wins and the runtime is patched.

---

## 10. Data acquisition mode (NEW)

The v2 pipeline supports **two SLC acquisition modes**, configurable in
`parameters.yaml`. **Mode A is the default** for new users / new AOIs;
**Mode B is the legacy override** for users who already have data on disk
(NEGOU's case for the Foumban AOI, where 37 ZIPs are already at
`D:\These\Article_Yap\results\SLAVES\set1`).

### 10.1 Mode A — automatic ASF download (default)

#### Inputs

- `aoi/aoi_selected.geojson` (from Step 3)
- `parameters.yaml::dates.start` and `dates.end`
- `parameters.yaml::sentinel1.orbit_direction` (`ASCENDING`)
- `parameters.yaml::sentinel1.polarization` (`VV`)
- `parameters.yaml::sentinel1.relative_orbit` (`59`, optional — auto-detected
  if not specified)
- `parameters.yaml::asf.username` and `asf.password` (NASA Earthdata Login)

#### Workflow

1. **Query** (Step 4) — `scripts/asf_query.py` uses the
   [`asf_search`](https://github.com/asfadmin/Discovery-asf_search)
   Python package to issue an ASF Vertex query:

   ```python
   import asf_search as asf
   results = asf.geo_search(
       intersectsWith=aoi.geometry.iloc[0].wkt,
       platform=asf.PLATFORM.SENTINEL1A,
       processingLevel=asf.PRODUCT_TYPE.SLC,
       beamMode=asf.BEAMMODE.IW,
       polarization=asf.POLARIZATION.VV_VH,           # dual-pol acquisitions
       flightDirection=asf.FLIGHT_DIRECTION.ASCENDING,
       relativeOrbit=59,                              # explicit pin
       start=dates.start,
       end=dates.end,
   )
   df = results.to_dataframe(...)
   df.to_csv('inventory/asf_query.csv')
   ```

   Output: `inventory/asf_query.csv` (one row per scene, with
   `sceneName`, `startTime`, `stopTime`, `relativeOrbit`,
   `perpendicularBaseline`, `centerLat`, `centerLon`, `granuleType`,
   `bytes`, `url`, `wkt`).

2. **Filter** (Step 4) — apply `inventory.exclude_dates` and
   `inventory.exclude_scene_ids` from `parameters.yaml`. For Foumban
   v2 the 5 known-bad dates are removed, leaving ≈ 33 scenes.

3. **Download** (Step 5) — `scripts/asf_download.py` uses PyGMTSAR's
   `ASF` helper (in turn using `asf_search.download`) to download
   **only the IW2 subswath** of each scene:

   ```python
   from pygmtsar import ASF
   asf = ASF(username, password)
   asf.download(DATADIR, scene_names, subswath=2)
   ```

   This downloads only the manifest, the IW2 annotation XML, and the
   IW2 measurement TIFF — about 300 MB per scene instead of ~8 GB for
   the full SAFE archive.

   Output: SLC ZIPs in `DATADIR` (default `<output_root>/slc_cache/`).

#### Schema in `parameters.yaml`

```yaml
inventory:
  source: "asf"                                 # or "local"

  asf:
    username: "${ASF_USERNAME}"                 # use env var or .env
    password: "${ASF_PASSWORD}"
    cache_dir: "D:/These/Article_Yap/results/insar_processing/slc_cache"
    n_jobs: 4                                   # parallel downloads
    retries: 3
    timeout_seconds: 60

  exclude_dates:
    - "2025-04-02"
    - "2025-04-14"
    - "2025-04-20"
    - "2025-04-26"
    - "2025-10-11"
  exclude_scene_ids: []
```

Credentials live in env vars or a gitignored `.env` file — **never**
committed to the repo.

#### Acceptance

- Query returns ≥ 33 scenes after filtering.
- Each downloaded ZIP is a valid subswath archive (passes `S1.scan_slc`).
- Download is resumable via `.done` markers per scene.

### 10.2 Mode B — local archive (legacy)

#### Inputs

- `parameters.yaml::inventory.local.slc_input` directory of pre-existing
  ESA `.zip` archives.

#### Workflow

Skip Steps 4 and 5 (no ASF query, no download). Step 6 (scene-level
inventory) scans the local directory directly. Same exclusion logic
applies.

#### Schema in `parameters.yaml`

```yaml
inventory:
  source: "local"

  local:
    slc_input: "D:/These/Article_Yap/results/SLAVES/set1"

  exclude_dates: [ ... ]                        # same as Mode A
  exclude_scene_ids: []
```

This is the v1 behaviour preserved for Foumban replication.

### 10.3 Choice for v2 Foumban replication

For NEGOU's primary thesis run, **Mode B is recommended** because:
- The 37 ZIPs already exist at `D:\…\set1`.
- Re-downloading would consume ~12 GB and take 1–2 hours.
- Mode B guarantees byte-for-byte reproducibility of the v1 numerical
  result.

For future AOIs (e.g. Bamenda, Mt Cameroon, other CVL volcanoes), Mode A
will be the default — give the pipeline a shapefile and a date window,
and it acquires everything.

---

## 11. Output specification — exact Gastein output set (NEW)

Every file and figure produced by the Pechnikov reference notebook is
to be reproduced for Foumban, with paths adapted to the v2 repo
layout. All outputs land under `<output_root>/results/goldstein/` and
`<output_root>/results/restormer/` (the latter empty until Pass B is
run). Plus root-level `results/export_manifest.json`.

### 11.1 Data products (per pass)

| # | File | Format | Source cell (Gastein) | Purpose |
|---|---|---|---|---|
| 1 | `psfunction.tif` | GeoTIFF (LZW, EPSG:4326) | Cell 135 | PS Function map (mean/2σ amplitude stability) |
| 2 | `velocity_<pass>.tif` (e.g. `velocity_goldstein.tif`) | GeoTIFF | Cell 135 | LOS velocity, mm/yr (SBAS) |
| 3 | `velocity_ps_<pass>.tif` | GeoTIFF | Cell 135 | LOS velocity, mm/yr (PS) |
| 4 | `velocity_<pass>.json` | GeoJSON RFC 7946 | Cell 136 | SBAS velocity point cloud, attribute `velocity` rounded to nearest mm/yr |
| 5 | `velocity_ps_<pass>.json` | GeoJSON RFC 7946 | Cell 136 | PS velocity point cloud, same schema |
| 6 | `velocity_<pass>.vtk` | VTK structured grid | Cell 131 | DEM-draped 3D SBAS velocity for ParaView |
| 7 | `velocity_ps_<pass>.vtk` | VTK structured grid | Cell 131 | DEM-draped 3D PS velocity for ParaView |

**v1 additions kept in v2:**

| # | File | Format | Purpose |
|---|---|---|---|
| 8 | `velocity_<pass>_mm_month.tif` | GeoTIFF | LOS velocity in mm/month (derived) |
| 9 | `r_squared_<pass>.tif` | GeoTIFF | OLS R² of linear regression |
| 10 | `velocity_stl_<pass>.tif` | GeoTIFF | STL-trend velocity (mm/yr) |
| 11 | `velocity_<pass>.nc` | NetCDF (h5netcdf) | All 4 vars combined, EPSG:4326 |
| 12 | `displacement_<pass>.nc` | NetCDF | 29 dates of displacement, AOI clip |
| 13 | `timeseries_<pass>_at_pois.csv` | CSV | Njintout + 4 high-R² POIs time series |
| 14 | `folium_<pass>.html` | Folium HTML | Interactive web map (OSM + Esri imagery, AOI overlay, POI pins) |
| 15 | `export_manifest.json` | JSON | Sha256 hashes + sizes of every file, root-level |

**Optional NetCDF (v2 config flag `export.netcdf: true`):**

| # | File | Format | Source cell (Gastein) |
|---|---|---|---|
| 16 | `psfunction.nc` | NetCDF | Cell 134 (commented) |
| 17 | `velocity_<pass>.nc` (geographic) | NetCDF | Cell 134 (commented) |
| 18 | `velocity_ps_<pass>.nc` | NetCDF | Cell 134 (commented) |

### 11.2 Figures (PNG, 300 dpi for print + 96 dpi web variant)

#### From the SBAS pipeline (Steps 9–16)

| # | Figure | Source cell (Gastein) | Foumban filename |
|---|---|---|---|
| 1 | Sentinel-1 scenes approximate location (initial) | Cell 36 | `inventory_scene_locations.png` |
| 2 | Sentinel-1 scenes approximate location (after reframe) | Cell 39 | `inventory_after_reframe.png` |
| 3 | Sentinel-1 frame on DEM | Cell 45 | `dem_with_frames.png` |
| 4 | PS Function map | Cell 62 | `psfunction.png` |
| 5 | SBAS Baseline graph (initial) | Cell 57 | `baseline_graph.png` |
| 6 | Multi-look phase grid (8 pairs) | Cell 68 | `mlook_phase_grid.png` |
| 7 | Multi-look correlation grid | Cell 69 | `mlook_correlation_grid.png` |
| 8 | SBAS stack correlation | Cell 73 | `sbas_stack_correlation.png` |
| 9 | SBAS unwrap phase grid (8 pairs) | Cell 76 | `sbas_unwrap_grid.png` |
| 10 | SBAS connected components grid | Cell 77 | `sbas_conncomp_grid.png` |
| 11 | SBAS trend phase grid (8 pairs) | Cell 81 | `sbas_trend_grid.png` |
| 12 | SBAS phase - trend grid (8 pairs) | Cell 82 | `sbas_phase_minus_trend_grid.png` |
| 13 | SBAS Pairs Quality | Cell 87 | `sbas_pairs_quality.png` |
| 14 | SBAS Baseline graph (filtered, best pairs) | Cell 88 | `baseline_graph_best.png` |
| 15 | Best SBAS Phase - Trend grid | Cell 89 | `best_sbas_phase_minus_trend_grid.png` |
| 16 | Best SBAS Connected Components grid | Cell 90 | `best_sbas_conncomp_grid.png` |
| 17 | SBAS Cumulative LOS Displacement grid (every 3rd date) | Cell 94 | `sbas_displacement_grid.png` |
| 18 | SBAS LOS Velocity STL Decompose (2-panel: ra + ll) | Cell 99 | `sbas_velocity_2panel.png` |
| 19 | SBAS LOS Displacement STL Decompose (POI + POI₀ time series) | Cell 100 | `sbas_poi_timeseries.png` |

#### From the PS pipeline (Step 17)

| # | Figure | Source cell (Gastein) | Foumban filename |
|---|---|---|---|
| 20 | PS Single-Look phase grid (8 pairs) | Cell 105 | `ps_phase_grid.png` |
| 21 | PS Single-Look correlation grid | Cell 106 | `ps_correlation_grid.png` |
| 22 | PS Single-Look phase (corr ≥ 0.5) grid | Cell 107 | `ps_phase_filtered_grid.png` |
| 23 | PS Stack Correlation | Cell 112 | `ps_stack_correlation.png` |
| 24 | PS Cumulative LOS Displacement grid | Cell 118 | `ps_displacement_grid.png` |
| 25 | PS LOS Velocity STL Decompose (2-panel) | Cell 123 | `ps_velocity_2panel.png` |
| 26 | PS LOS Displacement STL Decompose (POI + POI₀) | Cell 124 | `ps_poi_timeseries.png` |

#### From the comparison + 3D viewer (Steps 18–19)

| # | Figure | Source cell (Gastein) | Foumban filename |
|---|---|---|---|
| 27 | SBAS vs PS Cross-Comparison scatter | Cell 127 | `sbas_vs_ps_scatter.png` |
| 28 | 3D PyVista viewer screenshot (2-panel: SBAS + PS) | Cell 132 | `viewer3d.png` |

#### v1 article-targeted figures kept in v2

| # | Figure | v1 source | Foumban filename |
|---|---|---|---|
| 29 | Velocity map full AOI (R² ≥ 0.3 mask) with Njintout pin | v1 Step 15 | `velocity_<pass>.png` |
| 30 | Njintout zoom (full + R²-masked, 0.04° half-width) | v1 Step 15 | `njintout_zoom_<pass>.png` |
| 31 | Njintout time series with 3 event markers (mid-Jul / mid-Aug / 2025-09-19) | v1 Step 15 | `njintout_timeseries_<pass>.png` |

### 11.3 Per-spec output mapping

Each spec in `docs/v2_specs/spec_step{N}_*.md` declares which subset of
the above outputs it owns. The acceptance test for spec N is that
**every owned output exists and is non-empty after the script runs**.

| Spec | Owns outputs |
|---|---|
| Step 4 (ASF query) | `inventory/asf_query.csv` |
| Step 5 (ASF download) | SLC ZIPs in `slc_cache/` (Mode A) |
| Step 6 (inventory) | `inventory/slc_inventory.csv`, `inventory/scene_footprints_preview.html`, fig 1 |
| Step 7 (burst sel.) | `bursts/burst_selection.csv`, `bursts/burst_selection_preview.html` |
| Step 8 (DEM/orbits) | `dem/dem_cameroon_glo30.nc`, fig 3 |
| Step 9 (preprocessing) | `stack/raw_stack/`, fig 2 |
| Step 10 (SBAS pairs) | `interferograms/pairs_list.csv`, fig 5 |
| Step 11 (PSF) | `interferograms/psf/psfunction.nc`, fig 4 |
| Step 12 (Goldstein) | `interferograms/goldstein/*.nc`, figs 6–7 |
| Step 14 (SNAPHU) | `unwrapped/goldstein/*.nc`, figs 8–10 |
| Step 15 (inversion) | `displacement/goldstein/*.nc`, fig 11–12, 17 |
| Step 16 (velocity SBAS) | `velocity/goldstein/*.nc`, figs 13–16, 18–19 |
| Step 17 (PS analysis) | `velocity_ps/goldstein/*.nc`, figs 20–26 |
| Step 18 (SBAS vs PS) | fig 27 |
| Step 19 (export + 3D) | files 1–18, figs 28–31 |

---

## 12. References

### 12.1 Software

- **PyGMTSAR** — Pechnikov A. (2023). PyGMTSAR: open-source SBAS-InSAR
  Python framework. GitHub repository
  ([github.com/mobigroup/gmtsar](https://github.com/mobigroup/gmtsar)).
- **GMTSAR** — Sandwell D. T., Mellors R., Tong X., Wei M., Wessel P.
  (2011). Open Radar Interferometry Software for Mapping Surface
  Deformation. *Eos*, 92, 234.
- **SNAPHU** — Chen C. W., Zebker H. A. (2000). Network approaches to
  two-dimensional phase unwrapping: Intractability and two new
  algorithms. *Journal of the Optical Society of America A*, 17(3),
  401–414.
- **`asf_search`** — Alaska Satellite Facility (2024). Discovery-asf_search:
  ASF Vertex API Python client.
  ([github.com/asfadmin/Discovery-asf_search](https://github.com/asfadmin/Discovery-asf_search)).
- **PyVista** — Sullivan C. B., Kaszynski A. (2019). PyVista: 3D plotting
  and mesh analysis through a streamlined interface for the Visualization
  Toolkit (VTK). *JOSS*, 4(37), 1450.

### 12.2 Methods

- **SBAS algorithm** — Berardino P., Fornaro G., Lanari R., Sansosti E.
  (2002). A new algorithm for surface deformation monitoring based on
  small baseline differential SAR interferograms. *IEEE TGRS*, 40(11),
  2375–2383.
- **Persistent Scatterer interferometry** — Ferretti A., Prati C., Rocca
  F. (2001). Permanent scatterers in SAR interferometry. *IEEE TGRS*,
  39(1), 8–20.
- **Goldstein adaptive filter** — Goldstein R. M., Werner C. L. (1998).
  Radar interferogram filtering for geophysical applications. *GRL*,
  25(21), 4035–4038.
- **AP-Goldstein extension** — Chi M. (2021). An adaptive Goldstein
  filter based on local fringe density for InSAR phase noise
  suppression.
- **STL decomposition** — Cleveland R. B., Cleveland W. S., McRae J. E.,
  Terpenning I. (1990). STL: A seasonal–trend decomposition procedure
  based on loess. *Journal of Official Statistics*, 6(1), 3–73.
- **Restormer Transformer (deferred)** — Zamir S. W., Arora A., Khan S.,
  Hayat M., Khan F. S., Yang M.-H. (2022). Restormer: Efficient
  transformer for high-resolution image restoration. *CVPR*, 5728–5739.

### 12.3 Geological context

- **Cameroon Volcanic Line** — Déruelle B., Ngounouno I., Demaiffe D.
  (2007). The "Cameroon hot line" (CHL): A unique example of active
  alkaline intraplate structure in both oceanic and continental
  lithospheres. *Comptes Rendus Geoscience*, 339(9), 589–600.
- **Tropical-laterite landslide mechanism** — Wasowski J., Bovenga F.
  (2014). Investigating landslides and unstable slopes with satellite
  Multi Temporal Interferometry: Current issues and future
  perspectives. *Engineering Geology*, 174, 103–138.
- **Inverse-velocity / tertiary creep** — Fukuzono T. (1985). A new
  method for predicting the failure time of a slope.

### 12.4 Predecessor repository

- **v1 implementation** — NEGOU J. (2026). `insar-subsidence-monitoring`.
  GitHub:
  [github.com/NEGOUJospen/insar-subsidence-monitoring](https://github.com/NEGOUJospen/insar-subsidence-monitoring).
  Headline result: +5.85 mm yr⁻¹ LOS velocity at the Njintout failure
  point (R² = 0.35), 16-month Sentinel-1 SBAS over the Foumban AOI.

---

*End of project description. Subsequent specs in `docs/v2_specs/` operationalise each step listed in §7.*
