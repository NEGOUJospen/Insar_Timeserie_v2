# Spec Step 17 — Single-Look PS Analysis (v2 NEW) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/ps_analysis.py` (called from `notebooks/15_ps_analysis.ipynb`)

The v2 single-look Persistent-Scatterer pass at native S1 resolution
(~14 m posting). Re-uses the SBAS-derived trend from Step 15 as the
long-wavelength backbone, applies **1D temporal unwrapping**
(`sbas.unwrap1d`) instead of SNAPHU's 2D spatial unwrapping (much
faster on a high-resolution grid), and yields a sparse but precise
velocity point cloud over high-coherence pixels (γ ≥ 0.6). Renders
figs 20, 21, 22, 23, 24, 25, 26.

This is the **central new analysis** added by v2 over v1.

---

## 17.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | preprocessed stack (Step 9), `interferograms/pairs_list.csv` + `pairs_quality.csv` (filtered to `pairs_best` from Step 16), `interferograms/psf/psfunction.nc` (Step 11), `displacement/goldstein/trend_phase.nc` (Step 15), `velocity/goldstein/velocity_linear.nc` (Step 16, for plotting reference) |
| Outputs | `velocity_ps/goldstein/intf_ps.zarr`, `velocity_ps/goldstein/ps_displacement_timeseries.nc`, `velocity_ps/goldstein/velocity_ps_linear.nc`, `velocity_ps/goldstein/velocity_ps_stl.nc`, `velocity_ps/goldstein/ps_stl_decomposition.nc`, figs 20–26 |
| Wall-clock | ~45–75 min (full-resolution multi-look + lstsq) |
| Memory | peak ~10 GiB (full-res grid is ~16× larger than SBAS multilooked) |
| Disk | PS Zarr ~8 GB, displacement ~3 GB |

## 17.2 Algorithm

```python
import numpy as np
import xarray as xr
from pygmtsar import Stack

sbas         = Stack(WORKDIR).set_reference(REFERENCE)
psfunction   = xr.open_dataarray('interferograms/psf/psfunction.nc')
trend_sbas   = xr.open_dataarray('displacement/goldstein/trend_phase.nc')
pairs_best   = pd.read_csv('velocity/goldstein/pairs_best.csv')   # written by Step 16

# 1. Resolve dates from pairs_best (subset of Step 16's 29 dates)
pairs, dates = sbas.get_pairs(pairs_best, dates=True)

# 2. Re-build interferograms at SINGLE-LOOK resolution (Pechnikov cell 103)
data      = sbas.open_data(dates)
intensity = sbas.multilooking(np.square(np.abs(data)),
                               wavelength=ps.multilook_wavelength_m)        # 30, NO coarsen
phase     = sbas.phasediff(pairs, data)
phase     = sbas.multilooking(phase,
                               weight=psfunction,                            # PSF-weighted (same as SBAS)
                               wavelength=ps.multilook_wavelength_m)        # 30
corr      = sbas.correlation(phase, intensity)
intf      = sbas.interferogram(phase)
ds_ps = sbas.sync_cube(xr.merge([intf, corr]), 'intf_ps')                   # ← materialise to disk
intf_ps = ds_ps.phase
corr_ps = ds_ps.correlation

# 3. Visualise the PS interferogram fields BEFORE filtering (figs 20, 21)
write_done('velocity_ps/goldstein/log/ps_interferograms.done')
import matplotlib.pyplot as plt
render_phase_grid (intf_ps[:8],   'velocity_ps/goldstein/ps_phase_grid.png')        # fig 20
render_corr_grid  (corr_ps[:8],   'velocity_ps/goldstein/ps_correlation_grid.png')  # fig 21
render_phase_filtered(intf_ps.where(corr_ps >= 0.5)[:8],
                                  'velocity_ps/goldstein/ps_phase_filtered_grid.png')  # fig 22

# 4. Interpolate SBAS trend onto PS resolution (Pechnikov cell 109)
trend_ps = trend_sbas.interp_like(intf_ps.sel(pair=pairs_best.pair.values),
                                   method='linear')

# 5. Stack-mean correlation; mask at PSCORRLIMIT
PSCORRLIMIT = ps.pscorrlimit                                                 # 0.6
corr_ps_stack = corr_ps.sel(pair=pairs_best.pair.values).mean('pair')
corr_ps_stack = sbas.sync_cube(corr_ps_stack, 'corr_ps_stack')
render_stack_correlation(corr_ps_stack, PSCORRLIMIT,
                         'velocity_ps/goldstein/ps_stack_correlation.png')   # fig 23

# 6. 1D TEMPORAL UNWRAP (Pechnikov cell 113) — instead of SNAPHU 2D
disp_ps_pairs = sbas.los_displacement_mm(
    sbas.unwrap1d(
        sbas.wrap(intf_ps - trend_ps).where(corr_ps_stack > PSCORRLIMIT)
                                       .sel(pair=pairs_best.pair.values)
    )
)
disp_ps_pairs = sbas.sync_cube(disp_ps_pairs, 'disp_ps_pairs')

# 7. COHERENCE-WEIGHTED LSQ inversion (same as Step 15 but on PS pairs)
disp_ps = sbas.lstsq(disp_ps_pairs, corr_ps.sel(pair=pairs_best.pair.values))
disp_ps = sbas.sync_cube(disp_ps, 'disp_ps')
disp_ps.to_netcdf('velocity_ps/goldstein/ps_displacement_timeseries.nc',
                   engine='h5netcdf')

# 8. STL + LINEAR velocity (same as Step 16, but on PS displacement)
stl_ps   = compute_stl_per_pixel(disp_ps, period=12, robust=True, n_jobs=8)
velocity_ps_linear  = nan_aware_ols_linear_velocity(disp_ps)                 # incl. R²
velocity_ps_stl     = (stl_ps.trend.isel(date=-1) - stl_ps.trend.isel(date=0)) / years

stl_ps.to_netcdf('velocity_ps/goldstein/ps_stl_decomposition.nc', engine='h5netcdf')
velocity_ps_linear.to_netcdf('velocity_ps/goldstein/velocity_ps_linear.nc', engine='h5netcdf')
xr.Dataset({'velocity_mm_per_year': velocity_ps_stl}).to_netcdf(
    'velocity_ps/goldstein/velocity_ps_stl.nc', engine='h5netcdf')

# 9. Final visualisations (figs 24, 25, 26)
render_displacement_grid(disp_ps[::3],            'velocity_ps/goldstein/ps_displacement_grid.png')   # fig 24
render_velocity_2panel  (velocity_ps_stl,         'velocity_ps/goldstein/ps_velocity_2panel.png')      # fig 25
render_poi_timeseries   (disp_ps, stl_ps, POI, POI0,
                                                  'velocity_ps/goldstein/ps_poi_timeseries.png')       # fig 26
```

## 17.3 Authoritative parameters

```yaml
ps:
  multilook_wavelength_m: 30          # native single-look ≈ 14 m posting after multilook
  pscorrlimit:            0.6         # high-coherence pixel mask (sparse but precise)
  passes:                 ["goldstein"]

  # Reuse from Step 16
  stl_period_months:      12
  stl_seasonal_window:    7
  stl_robust:             true
  n_jobs:                 8
```

| Parameter | Value | Why |
|---|---|---|
| `multilook_wavelength_m` | **30** | matches Pechnikov; produces ~14 m posting in geo-coords (single-look S1 resolution) |
| `pscorrlimit` | **0.6** | much stricter than SBAS's 0.080; PS only retains pixels with consistent high coherence across 145 pairs (urban / exposed bedrock / building debris) |

## 17.4 Why 1D unwrapping instead of SNAPHU 2D

For the high-resolution PS grid (~14 m posting, ~16× more pixels than
SBAS), SNAPHU 2D would take hours and may produce poor results because:

1. **Sparse mask** — at `PSCORRLIMIT=0.6` only ~5–10 % of pixels survive.
   SNAPHU 2D needs spatially-connected pixels; the sparse mask
   fragments into many tiny components.
2. **Trend already removed** — Step 15's SBAS trend is interpolated to
   PS resolution and subtracted before unwrapping. The remaining
   signal is a small high-frequency residual; per-pixel temporal
   unwrapping is sufficient.
3. **Faster** — `unwrap1d` is per-pixel, runs in seconds; SNAPHU 2D
   on the full grid takes hours.

Pechnikov's pattern (cell 113):
- `wrap(intf_ps - trend_ps)` — re-wrap the residual to [-π, π]
- `unwrap1d(...)` — temporal unwrap of the per-pixel time series

## 17.5 Output schema

| File | Vars | Shape | Notes |
|---|---|---|---|
| `intf_ps.zarr` | `phase`, `correlation` | (pair, y_PS, x_PS) | full-resolution interferograms |
| `ps_displacement_timeseries.nc` | LOS in mm | (date, y_PS, x_PS) | 29 dates × ~14 m grid |
| `velocity_ps_linear.nc` | `velocity_mm_per_year`, `r_squared` | (y_PS, x_PS) | NaN-aware OLS at PS resolution |
| `velocity_ps_stl.nc` | `velocity_mm_per_year` | (y_PS, x_PS) | STL endpoint slope |
| `ps_stl_decomposition.nc` | `trend`, `seasonal`, `residual` | (date, y_PS, x_PS) | per-pixel STL components |

## 17.6 Expected v2 result (Foumban)

| Metric | Expected |
|---|---|
| PS pixels (γ ≥ 0.6 mask) | **≥ 1 000** over AOI |
| PS velocity at Njintout | **agrees in sign** with SBAS (+ve) |
| PS R² at Njintout | should exceed SBAS (better at native resolution) |
| PS posting | ~14 m (vs SBAS's ~50 m) |
| AOI scarp (Njintout) refinement | better-resolved 10–50 m scarp width |

The PS layer is **sparse but precise** — only ~5–10 % of AOI pixels
have a velocity estimate, but those pixels are at native resolution
and have very high R². This is complementary to the SBAS layer
(spatially complete, lower precision per pixel).

## 17.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use SNAPHU 2D on the full-resolution PS grid | `sbas.unwrap1d` is per-pixel temporal; SNAPHU 2D would take hours and over-fragment because the sparse PS mask isn't spatially connected |
| Forget to subtract the SBAS trend before `wrap` + `unwrap1d` | Without trend removal, the residual signal is too large for 1D unwrap to converge |
| Set `PSCORRLIMIT < 0.5` | Defeats the purpose of PS — you'd get a noisy point cloud, not a sparse but precise one |
| Skip `weight=psfunction` in PS multilooking | PSF weighting is just as important at PS resolution as at SBAS resolution |
| Run STL on the full-resolution PS displacement WITHOUT the high-coherence mask | The masked pixels (γ < 0.6) have NaN displacement; STL handles NaN gracefully, but the runtime would be wasted computing on NaN. Mask first |
| Re-use the SBAS `pairs_quality.csv` for PS pair filtering | The PS analysis only operates on the BEST pairs already selected in Step 16; no further pair filtering is applied |
| Use `xr.polyfit` for the PS linear velocity | Same datetime64 underflow as Step 16; use the same NaN-aware closed-form OLS |
| Materialise the PS Zarr as numpy-backed | The full-res cube is too large for memory; use `sync_cube` to disk-back |

## 17.8 Validation gates

- `velocity_ps/goldstein/intf_ps.zarr` opens with `xr.open_zarr`
  and has shape matching the full-resolution stack.
- `ps_displacement_timeseries.nc` has shape `(29, y_PS, x_PS)`.
- `velocity_ps_linear.nc::velocity_mm_per_year` has **≥ 1 000** finite
  pixels over the AOI extent.
- PS velocity at Njintout has the same sign as SBAS (+ve).
- All 7 figures (20, 21, 22, 23, 24, 25, 26) exist.
- Folium-style preview renders without `Object of type Timestamp ...`
  errors (PS uses the same date-handling pattern as SBAS).

## 17.9 Memory considerations

The full-resolution PS grid is ~16× larger than the SBAS multilooked
grid. Memory peaks during:

- **Multilooking** — wavelength=30 with no coarsen produces a ~10 GB
  per-pair Dask graph; `sync_cube` materialises it page by page from
  disk.
- **lstsq** — same disk-backed Dask DataArray pattern as Step 15.
- **STL** — per-pixel joblib parallel; chunked over y/x.

If memory peaks above 11 GiB, lower `n_jobs` from 8 to 4 in the STL
step. The trade-off is wall-clock × ~2.

## 17.10 Notebook conventions

`notebooks/15_ps_analysis.ipynb`:

- Autoreload boilerplate.
- Cell 1: load Step 11 PSF, Step 15 trend, Step 16 pairs_best.
- Cell 2: PS multilooking + correlation + interferogram + sync_cube;
  write `.done`; render figs 20, 21, 22.
- Cell 3: stack correlation + 1D unwrap + lstsq + sync_cube;
  render fig 23.
- Cell 4: STL + linear OLS at PS resolution; save NetCDFs.
- Cell 5: render figs 24, 25, 26.
- Final cell: print PS pixel count, PS velocity at Njintout, sign
  agreement with SBAS.

---

*Next:* [Step 18 — SBAS vs PS cross-comparison](spec_step18_sbas_vs_ps.md)
