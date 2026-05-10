# Spec Step 14 — SNAPHU 2D Phase Unwrapping (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/unwrapping.py` (called from `notebooks/12_unwrapping.ipynb`)

For each of the 145 pairs in `intf_sbas.zarr`, runs the SNAPHU
statistical network-flow algorithm (Chen & Zebker 2000) to unwrap the
wrapped phase into absolute LOS phase, masked at the **tropical-tuned
coherence threshold of γ ≥ 0.080** (NOT the literature default 0.125
— see §14.5 below). Saves the unwrapped phase + connected-component
labels per pair. Renders figs 8 (stack correlation), 9 (unwrap grid),
10 (conncomp grid).

---

## 14.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `interferograms/goldstein/intf_sbas.zarr` (Step 12) |
| Outputs | `unwrapped/goldstein/unwrap_sbas.zarr` (per-pair `phase` + `conncomp`), `unwrapped/goldstein/unwrap_report.json`, `unwrapped/goldstein/quality_metrics_goldstein.csv`, figs 8 (`sbas_stack_correlation.png`), 9 (`sbas_unwrap_grid.png`), 10 (`sbas_conncomp_grid.png`) |
| Wall-clock | ~25–40 min for 145 pairs (SNAPHU is single-threaded per pair, parallelised via Dask) |
| Memory | peak ~7 GiB |
| Disk | ~6 GB Zarr cube |

## 14.2 Algorithm

```python
import xarray as xr
from pygmtsar import Stack

sbas = Stack(WORKDIR).set_reference(REFERENCE)
ds_sbas = xr.open_zarr('interferograms/goldstein/intf_sbas.zarr')
intf_sbas = ds_sbas.phase
corr_sbas = ds_sbas.correlation

# 1. Stack-mean correlation map (used as MASK for unwrapping)
corr_sbas_stack = corr_sbas.mean('pair')
corr_sbas_stack = sbas.sync_cube(corr_sbas_stack, 'corr_sbas_stack')

# 2. Apply tropical-tuned coherence threshold (v1 finding)
CORRLIMIT = unwrapping.coherence_threshold        # 0.080  ← NOT 0.125

# 3. Render fig 8 — masked stack correlation (Pechnikov cell 73)
plt.figure(figsize=(12, 4), dpi=300)
corr_sbas_stack.where(corr_sbas_stack >= CORRLIMIT).plot.imshow(
    cmap='gray', vmin=0, vmax=1)
plt.title('SBAS Stack Correlation')
plt.savefig('unwrapped/goldstein/sbas_stack_correlation.png', dpi=300, bbox_inches='tight')

# 4. Run SNAPHU per pair, with conncomp output (Pechnikov cell 74)
unwrap_sbas = sbas.unwrap_snaphu(
    intf_sbas.where(corr_sbas_stack >= CORRLIMIT),
    corr_sbas,
    conncomp=True,                                # output connected-component labels
    defomax=unwrapping.defomax,                   # 0
    tile_rows=unwrapping.tile_rows,               # 1
    tile_cols=unwrapping.tile_cols,               # 4
    overlap_rows=unwrapping.overlap_rows,         # 100
    overlap_cols=unwrapping.overlap_cols,         # 100
)

# 5. Materialise (Pechnikov cell 75)
unwrap_sbas = sbas.sync_cube(unwrap_sbas, 'unwrap_sbas')

# 6. Quality + report
write_quality_metrics(unwrap_sbas, 'unwrapped/goldstein/quality_metrics_goldstein.csv')
write_unwrap_report(unwrap_sbas, CORRLIMIT, 'unwrapped/goldstein/unwrap_report.json')

# 7. Visualisation (after .done marker)
write_done('unwrapped/goldstein/log/unwrap.done')
import matplotlib.pyplot as plt
render_unwrap_grid (unwrap_sbas.phase[:8],   'unwrapped/goldstein/sbas_unwrap_grid.png')   # fig 9
render_conncomp_grid(unwrap_sbas.conncomp[:8], 'unwrapped/goldstein/sbas_conncomp_grid.png') # fig 10
```

SNAPHU operates on each pair independently. PyGMTSAR's
`unwrap_snaphu()` shells out to the SNAPHU C binary inside the Docker
container and parallelises across pairs using Dask.

## 14.3 Authoritative parameters

```yaml
unwrapping:
  coherence_threshold:    0.080      # tropical Foumban tuning — NOT 0.125 (v1 finding)
  defomax:                0          # max expected per-pixel deformation in cycles
  tile_rows:              1          # SNAPHU NTILEROW
  tile_cols:              4          # SNAPHU NTILECOL
  overlap_rows:           100        # SNAPHU ROWOVRLP
  overlap_cols:           100        # SNAPHU COLOVRLP
  passes:                 ["goldstein"]   # add "restormer" once Pass B is run
```

| Parameter | Value | Why |
|---|---|---|
| `coherence_threshold` | **0.080** | tropical Foumban tuning. Mean γ over the AOI ≈ 0.17. The literature default 0.125 leaves only 30.9 % of pixels eligible (heavily fragmented into 7 connected components); 0.080 yields **70.4 % coverage** with 4 connected components. v1 finding 2026-05-06 |
| `defomax` | 0 | max expected per-pixel deformation per pair, in 2π cycles. 0 = no deformation prior; SNAPHU will allow any unwrapping. For dense interferograms with strong fringes set to 1 (1 fringe = ~28 mm at C-band) |
| `tile_rows × tile_cols` | 1 × 4 | SNAPHU divides the scene into tiles, unwraps each, then stitches. (1, 4) means no azimuth-direction tiling, 4 tiles in range — good for the elongated IW2 swath geometry |
| `overlap_rows × overlap_cols` | 100 × 100 pixels | tile-stitching overlap. 100 px ≈ 5 km at multilooked resolution — large enough to absorb tile-edge phase ramps |

## 14.4 Output schema

### `unwrapped/goldstein/unwrap_sbas.zarr`

```
unwrap_sbas/
├── .zgroup
├── phase/          ← xarray.DataArray (pair, y, x), float32, radians (absolute)
└── conncomp/       ← xarray.DataArray (pair, y, x), int32, component labels (0 = masked)
```

### `unwrapped/goldstein/quality_metrics_goldstein.csv`

One row per pair:

```
pair, n_unwrapped_pixels, finite_pct, n_conncomp, max_conncomp_pct,
phase_min, phase_max, phase_mean, phase_std
```

### `unwrapped/goldstein/unwrap_report.json`

```json
{
  "n_pairs":                    145,
  "coherence_threshold":        0.080,
  "stack_finite_coverage_pct":  70.4,
  "stack_n_conncomp":           4,
  "median_per_pair_finite_pct": 68.2,
  "wallclock_min":              28.6,
  "snaphu_version":             "2.0.5",
  "tile_grid":                  [1, 4],
  "overlap":                    [100, 100]
}
```

## 14.5 The 0.080 threshold — v1 finding (2026-05-06)

The PyGMTSAR / Pechnikov default of `CORRLIMIT = 0.125` is calibrated
against mid-latitude semi-arid AOIs (the original Gastein notebook
target). It proved too aggressive for tropical Foumban: an empirical
sweep over γ ∈ {0.125, 0.100, 0.080, 0.060} on the v1 stack yielded:

| γ threshold | Pixel coverage | Connected components | Useful? |
|---|---|---|---|
| 0.125 | 30.9 % | 7 | over-fragmented; many pixels unrecoverable |
| 0.100 | 52.1 % | 5 | borderline |
| **0.080** | **70.4 %** | **4** | ← chosen |
| 0.060 | 75.1 % | 12 | over-fragmented again — too much noise admitted |

The trade-off has two axes:
- **Coverage** (more pixels = better spatial sampling of the
  deformation field).
- **Number of connected components** (fewer = more reliable
  unwrapping; 1 perfect component would mean phase ambiguities
  resolved consistently across the whole AOI).

The 0.080 sweet spot is **mandatory for v2 Foumban**. Using 0.125
would yield only 30 % coverage and degrade the velocity-map quality
substantially.

## 14.6 Figs 8 / 9 / 10

### fig 8 — SBAS Stack Correlation (Pechnikov cell 73)

`corr_sbas_stack.where(corr_sbas_stack >= CORRLIMIT)` — gray colormap,
shows which pixels survive the coherence mask.

### fig 9 — SBAS Phase grid (Pechnikov cell 76)

```python
zmin, zmax = np.nanquantile(unwrap_sbas.phase, [0.01, 0.99])
fg = unwrap_sbas.phase[:8].plot.imshow(
    col='pair', col_wrap=4, size=4, aspect=1.2,
    vmin=zmin, vmax=zmax, cmap='turbo')
fg.fig.suptitle('SBAS Phase, [rad]', y=1.05, fontsize=24)
```

### fig 10 — SBAS Connected Components grid (Pechnikov cell 77)

```python
fg = unwrap_sbas.conncomp[:8].plot.imshow(
    col='pair', col_wrap=4, size=4, aspect=1.2,
    cmap='tab10_r', vmin=0, vmax=10)
fg.fig.suptitle('SBAS Connected Components', y=1.05, fontsize=24)
```

## 14.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use `CORRLIMIT = 0.125` | **Mandatory in v2: 0.080** for tropical Foumban (v1 finding 2026-05-06) |
| Mask only intf_sbas, not corr_sbas, before SNAPHU | Pass `intf.where(corr_stack ≥ thresh)` AND the unmasked `corr` to `unwrap_snaphu`; SNAPHU uses the correlation as a confidence weight, not a mask |
| Set `tile_rows = tile_cols` for a square grid | The IW2 swath is elongated (azimuth >> range); (1, 4) follows the geometry |
| Set `overlap` < 50 px | Tile-edge phase ramps need at least ~2 km of overlap to align; 100 px ≈ 5 km is the validated value |
| Trust the unwrapped phase if `n_conncomp > 5` for the stack | Multiple connected components mean phase ambiguity is resolved separately in each region; the inversion in Step 15 will produce inconsistent absolute displacement at component boundaries. If `n_conncomp > 5`, lower the coherence threshold further (try 0.060) and accept noisier unwrapping |
| Run unwrap before Goldstein has finished its `sync_cube` | The Zarr file may be partially written; check for the `.done` marker from Step 12 first |
| Re-run Step 14 with a different `CORRLIMIT` and expect Step 15 caches to be valid | The `_checkpoint_detrended.nc` from Step 15 is keyed off the unwrap output; changing the threshold invalidates it |

## 14.8 Validation gates

- `unwrapped/goldstein/unwrap_sbas.zarr` opens with `xr.open_zarr(...)`
  and has shape `(145, ny, nx)`.
- `unwrap_sbas.phase` has finite values over **≥ 65 % of pixels** at
  `corr_sbas_stack ≥ 0.080`.
- `unwrap_report.json::stack_n_conncomp == 4` (or ≤ 5).
- `quality_metrics_goldstein.csv` has 145 rows.
- Median per-pair finite coverage ≥ 65 %.
- Figs 8, 9, 10 all exist and are non-empty.

## 14.9 Notebook conventions

`notebooks/12_unwrapping.ipynb`:

- Autoreload boilerplate.
- Cell 1: load Step 12 outputs.
- Cell 2: compute and materialise `corr_sbas_stack`; render fig 8.
- Cell 3: run `unwrap_snaphu`, materialise; write `.done`.
- Cell 4 (after `.done`): import matplotlib, render figs 9 + 10.
- Cell 5: print summary — n_conncomp, finite %, median per-pair γ.

---

*Next:* [Step 15 — Detrend + LSQ inversion](spec_step15_inversion.md)
