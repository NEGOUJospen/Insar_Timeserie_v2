# Spec Step 9 — Stack Preprocessing (reframe + align + geocode) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/preprocessing.py` (called from `notebooks/07_preprocessing.ipynb`)

The longest stage of the pipeline (~30–60 min for Foumban). Initialises
the PyGMTSAR `Stack`, extracts only the relevant burst pixels (reframe),
coregisters every secondary scene to the master via TOPS Enhanced
Spectral Diversity (align), and computes the radar↔geographic geocoding
lookup table. Resumable via `.done` markers under
`stack/raw_stack/log/`.

---

## 9.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `bursts/burst_selection.csv`, `dem/dem_cameroon_glo30.nc`, `orbits/*.EOF`, SLC ZIPs |
| Outputs | `stack/raw_stack/` (PRM, SLC, LED files; `trans.grd`, `trans_inv.grd`); `stack/preprocessing_report.json`; figs 2 (`stack/inventory_after_reframe.png`) |
| Wall-clock | ~30–60 min total — reframe ~10 min, align ~30 min (8 cores), geocode ~5 min |
| Memory | peak ~10 GiB (geocoding lookup with `coarsen=12`); requires headroom on the 13.65 GiB ceiling |
| Disk | `bursts/extracted/` ~42 GB; `stack/raw_stack/` ~5–10 GB |

## 9.2 Algorithm

```python
from pygmtsar import S1, Stack
from scripts._env import redirect_scratch_to_output_root

redirect_scratch_to_output_root()        # sets JOBLIB_TEMP_FOLDER + TMPDIR (NOT Dask)

# 1. Scan SLCs and initialise stack
DATADIR  = (cache_dir if inventory.source == "asf" else local.slc_input)
WORKDIR  = '<output_root>/stack/raw_stack'
SUBSWATH = 2
REFERENCE = '2025-02-25'

scenes = S1.scan_slc(DATADIR, subswath=SUBSWATH)
sbas = (Stack(WORKDIR, drop_if_exists=False)
        .set_scenes(scenes)
        .set_reference(REFERENCE))

# 2. Reframe — stitch + crop to AOI
aoi = gpd.read_file('aoi/aoi_buffered.geojson')
sbas.compute_reframe(aoi)                 # reads bursts/burst_selection.csv internally

# 3. Inventory after reframe (fig 2 — Pechnikov cell 39)
render_inventory_after_reframe(sbas, aoi, 'stack/inventory_after_reframe.png')

# 4. Align — TOPS ESD coregistration of every secondary to master
sbas.compute_align(n_jobs=preprocessing.align_n_jobs)

# 5. Optional backup before deleting bursts/extracted/  (v2: SKIP — keep_extracted=true)
if preprocessing.save_backup:
    sbas.backup('backup')

# 6. Geocoding lookup table — radar ↔ geographic
sbas.compute_geocode(preprocessing.geocode_coarsen)   # coarsen=12

# 7. Final report + write .done marker BEFORE any matplotlib import
write_preprocessing_report(sbas, 'stack/preprocessing_report.json')
Path('stack/raw_stack/log/preprocessing.done').write_text(timestamp)

# 8. AFTER .done marker: render visualisations
import matplotlib.pyplot as plt   # ← imported only here
render_post_geocode_preview(sbas, 'stack/preprocessing_preview.html')
```

The order is critical: **`.done` marker is written before any
matplotlib import** to avoid the joblib-loky/matplotlib hang on Windows
(see §9.6 pitfall).

## 9.3 Authoritative parameters

```yaml
preprocessing:
  geocode_coarsen:  12          # 30 m × 12 = ~360 m radar grid; fits 13.65 GiB RAM
  keep_extracted:   true        # MUST be true (see §9.5)
  save_backup:      false       # skip the backup copy (saves ~1–2 GB)
  align_n_jobs:     -1          # all logical cores (8 on this workstation)
```

| Parameter | Value | Why |
|---|---|---|
| `geocode_coarsen` | 12 | DEM is GLO-30 (30 m); radar grid resolution = 30 m × 12 = ~360 m. Default of 60 (~1800 m) is too coarse for a 32 km AOI; `coarsen=1` (full DEM) OOMs at our memory ceiling |
| `keep_extracted` | **true** | PRM `input_file` paths point to `bursts/extracted/*.tiff`; deleting the dir produces silent all-NaN data downstream (v1 finding 2026-05-05) |
| `save_backup` | false | The reframe is fast enough (~10 min) that re-running is acceptable; saves ~1–2 GB disk |
| `align_n_jobs` | -1 | All 8 logical cores; CPU-bound stage |

## 9.4 Output schema — `stack/raw_stack/`

```
stack/raw_stack/
├── trans.grd                ← radar → geographic lookup
├── trans_inv.grd            ← geographic → radar (used by Step 19 export)
│                             vars: 'lt' (lat), 'll' (lon)  — NOT 'lat'/'lon'
├── *.PRM                    ← per-scene processing-record metadata; references bursts/extracted/*.tiff
├── *.SLC                    ← per-scene reframed + aligned SLC binary
├── *.LED                    ← per-scene leader file
├── ENV                      ← global env settings
└── log/
    ├── reframe.done
    ├── align.done
    ├── geocode.done
    └── preprocessing.done   ← top-level marker
```

`stack/preprocessing_report.json`:

```json
{
  "n_scenes": 33,
  "reference_date": "2025-02-25",
  "subswath": 2,
  "geocode_coarsen": 12,
  "radar_grid_shape": [3528, 2898],
  "trans_inv_shape":  [3528, 2899],
  "wallclock_minutes": {"reframe": 10.2, "align": 32.7, "geocode": 4.8},
  "memory_peak_gib":  9.4
}
```

## 9.5 The `keep_extracted: true` mandate (v1 finding)

When `compute_reframe` runs, it extracts each scene's relevant burst
TIFFs into `bursts/extracted/<scene>/measurement/*.tiff`. The
subsequent PRM files reference these TIFFs directly via
`input_file = ../bursts/extracted/...`.

If `bursts/extracted/` is deleted (e.g. to free 42 GB):

- Subsequent calls like `Stack.open_data(dates)` return arrays of all
  NaN.
- Every downstream interferogram silently comes out empty.
- No error or warning is raised.

This is a **silent corruption**. v1 lost ~3 days to this in early May
2026. v2 makes `keep_extracted: true` the only allowed value; the spec
explicitly forbids deletion of `bursts/extracted/` until the entire
pipeline is finished.

## 9.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Delete `bursts/extracted/` after reframe | Keep it (`keep_extracted: true`); ~42 GB cost is bearable on D: |
| Import matplotlib **before** `compute_align` finishes | matplotlib + joblib-loky on Windows hang silently; always write the `.done` marker BEFORE any `import matplotlib`, then visualisation in a separate block |
| Set `geocode_coarsen=1` to "use the full DEM" | OOMs the 13.65 GiB ceiling for the Foumban AOI; coarsen=12 is the workstation-validated value |
| Trust `Stack.baseline_table()` if it raises `TypeError` | This is a known v1 PyGMTSAR upstream bug. **For v2: try without the patch first**; if `TypeError` recurs, apply the v1 class-level monkey patch from `scripts/preprocessing.py` |
| Run `compute_align` with `n_jobs > os.cpu_count()` | Each worker spawns a sub-process; oversubscription causes thrashing. `n_jobs=-1` auto-detects 8 cores |
| Skip the `compute_geocode` call | The lookup table is mandatory for Step 19 export; without `trans_inv.grd`, geocoding falls back to scipy.griddata path (slower and more memory-intensive) |
| Forget that `trans_inv.grd` uses `lt` (lat) and `ll` (lon) variable names — **NOT `lat` / `lon`** | Step 19 must look up `ds.lt` and `ds.ll`, not `ds.lat` and `ds.lon` (v1 finding) |
| Mix scratch redirection — putting Dask scratch on D: | Dask stays on **C:** SSD. JOBLIB_TEMP_FOLDER + TMPDIR go to D:. D: is HDD; Dask scratch on D: caused 25× slowdown in v1 |
| Run `compute_reframe` then immediately re-run with a different AOI | The Stack `WORKDIR` caches the previous reframe; pass `drop_if_exists=True` to start clean, or delete `stack/raw_stack/` |

## 9.7 Memory headroom — peak budget

| Stage | Peak RAM | Why |
|---|---|---|
| Reframe | ~3 GiB | per-scene burst stitching; sequential |
| Align (TOPS ESD, 8 workers) | ~7 GiB | concurrent FFTs across workers |
| Geocode (coarsen=12) | ~9 GiB | scipy/RegularGridInterpolator on the radar↔DEM lookup |
| Total ceiling | ~10 GiB | leaves 3.65 GiB headroom for OS + other processes |

`coarsen=8` would push geocoding peak to ~12 GiB and risk OOM;
`coarsen=12` is the validated value.

## 9.8 Validation gates

- `stack/raw_stack/trans.grd` and `trans_inv.grd` both exist and open
  with `xarray.open_dataset(..., engine='h5netcdf')`.
- `trans_inv.grd` has dims `(y, x)` and variables **`lt`, `ll`** (not
  `lat`, `lon`).
- `stack/raw_stack/` contains 33 sets of `.PRM` + `.SLC` + `.LED` files
  (one per retained scene).
- `Stack.open_data([REFERENCE])[0]` returns a non-NaN xarray DataArray
  (proves `bursts/extracted/` is intact and the PRM links work).
- `stack/preprocessing_report.json` parses cleanly and reports
  `n_scenes == 33`, `subswath == 2`, `geocode_coarsen == 12`.
- All 4 `.done` markers (reframe / align / geocode / preprocessing)
  are present.
- `stack/inventory_after_reframe.png` (fig 2) exists.

## 9.9 Notebook conventions

`notebooks/07_preprocessing.ipynb`:

- Autoreload boilerplate.
- Pre-flight checks: free disk on D: (need ≥ 60 GB headroom for
  extraction + stack), Docker container alive, conda env importable.
- Run `compute_reframe`, then `compute_align`, then `compute_geocode`
  in sequence — each in its own cell so re-running the notebook can
  resume from the last completed step.
- After all three: write `.done` marker, then visualisation cells.

---

*Next:* [Step 10 — SBAS pair network](spec_step10_sbas_pairs.md)
