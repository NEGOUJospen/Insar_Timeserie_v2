# Spec Step 15 — Detrend + Coherence-Weighted LSQ Inversion (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/inversion.py` (called from `notebooks/13_inversion.ipynb`)

For each of the 145 unwrapped pairs from Step 14, removes a 10 km
Gaussian long-wavelength trend (atmospheric / orbital), runs the
coherence-weighted SBAS least-squares inversion (Berardino et al.
2002), and converts to LOS displacement in mm. The detrended phase
stack is checkpointed to disk (~5.7 GB) for resumability. Renders figs
11, 12, 17.

This is the **most memory-intensive** spec in the v2 pipeline. Four v1
quirks are mandatory to internalise before running it (see §15.6).

---

## 15.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `unwrapped/goldstein/unwrap_sbas.zarr` (Step 14) |
| Outputs | `displacement/goldstein/_checkpoint_detrended.nc` (~5.7 GB), `displacement/goldstein/trend_phase.nc`, `displacement/goldstein/displacement_timeseries.nc`, `displacement/goldstein/pairs_quality.csv`, figs 11 (`sbas_trend_grid.png`), 12 (`sbas_phase_minus_trend_grid.png`), 17 (`sbas_displacement_grid.png`) |
| Wall-clock | ~25–40 min total |
| Memory | peak ~10 GiB (close to 13.65 GiB ceiling — see §15.7) |
| Disk | checkpoint ~5.7 GB; displacement ~1.2 GB |

## 15.2 Algorithm

```python
import numpy as np
import xarray as xr
import scipy.ndimage
from pygmtsar import Stack
import dask

sbas = Stack(WORKDIR).set_reference(REFERENCE)
unwrap_sbas = xr.open_zarr('unwrapped/goldstein/unwrap_sbas.zarr')

# 1. DETREND — using scipy.ndimage.gaussian_filter (NOT sbas.gaussian)
#
# v1 finding: sbas.gaussian uses Dask map_overlap with depth>chunks,
# which fails silently on our stack size. Replace with scipy in-memory.
sigma_pixels = inversion.detrend_wavelength_m / pixel_size_m   # ~200 px for 10 km / 50 m
trend_chunks = []
stddev_per_pair = []                                            # accumulate INSIDE the loop
for pair_idx in range(unwrap_sbas.dims['pair']):
    phase = unwrap_sbas.phase.isel(pair=pair_idx).values        # (y, x), float32
    trend = scipy.ndimage.gaussian_filter(
        np.where(np.isfinite(phase), phase, 0.0),
        sigma=sigma_pixels,
        mode='constant',
    )
    detrended = phase - trend
    # Per-pair stddev — INSIDE the loop, not after; computing
    # nanstd on the full (145, ny, nx) stack creates a float64 copy
    # that OOMs at our memory ceiling.
    stddev_per_pair.append(float(np.nanstd(detrended)))
    trend_chunks.append(trend.astype(np.float32))

trend_phase = xr.DataArray(
    np.stack(trend_chunks),
    coords=unwrap_sbas.phase.coords,
    dims=unwrap_sbas.phase.dims,
)
trend_phase.to_netcdf('displacement/goldstein/trend_phase.nc',
                      engine='h5netcdf')

# 2. PERSIST DETRENDED STACK to disk-backed Dask DataArray
#
# v1 finding: passing a numpy-backed DataArray to sbas.lstsq creates
# an in-memory graph that materialises ~1.91 GB at every chunk
# boundary, causing repeated OOMs. Use a lazy disk-backed Dask
# DataArray instead.
detrended = unwrap_sbas.phase - trend_phase
detrended.to_netcdf(
    'displacement/goldstein/_checkpoint_detrended.nc',
    engine='h5netcdf',
    encoding={'phase': {'chunksizes': (1, 512, 512), 'zlib': False}},
)
detrended_lazy = xr.open_dataarray(
    'displacement/goldstein/_checkpoint_detrended.nc',
    engine='h5netcdf',
    chunks={'pair': 1, 'y': 512, 'x': 512},
)

# 3. ATTACH ref/rep AUX COORDS — required by Stack.lstsq → get_pairs
#
# v1 finding: Stack.lstsq calls Stack.get_pairs internally, which
# inspects ref/rep coords on the stack object. If the stack subset
# (after masking by best pairs in Step 16) loses these coords, lstsq
# raises KeyError 'ref'.
detrended_lazy = detrended_lazy.assign_coords(
    ref=('pair', baseline_pairs.ref.values),
    rep=('pair', baseline_pairs.rep.values),
)

# 4. RUN COHERENCE-WEIGHTED LSQ
#
# Berardino et al. 2002 §III. weighted_residual = corr × residual.
displacement_phase = sbas.lstsq(
    detrended_lazy,
    corr_sbas,
)
displacement_mm = sbas.los_displacement_mm(displacement_phase)
displacement_mm.to_netcdf(
    'displacement/goldstein/displacement_timeseries.nc',
    engine='h5netcdf',
)

# 5. PERSIST per-pair stddev for Step 16
pd.DataFrame({
    'pair':   list(unwrap_sbas.pair.values),
    'stddev': stddev_per_pair,
}).to_csv('displacement/goldstein/pairs_quality.csv', index=False)

# 6. WRITE .done BEFORE any matplotlib import
write_done('displacement/goldstein/log/inversion.done')
import matplotlib.pyplot as plt
render_trend_grid       (trend_phase[:8],            'displacement/goldstein/sbas_trend_grid.png')
render_phase_minus_trend(unwrap_sbas.phase[:8] - trend_phase[:8],
                         'displacement/goldstein/sbas_phase_minus_trend_grid.png')
render_displacement_grid(displacement_mm[::3],       'displacement/goldstein/sbas_displacement_grid.png')
```

## 15.3 Authoritative parameters

```yaml
inversion:
  detrend_wavelength_m:    10000        # 10 km Gaussian high-pass
  pair_quality_limit:      2            # used in Step 16
  pair_quality_iterations: 2            # used in Step 16
  passes:                  ["goldstein"]
```

| Parameter | Value | Why |
|---|---|---|
| `detrend_wavelength_m` | 10 000 | suppresses long-wavelength tropospheric and orbital fringes; 10 km matches Pechnikov + the InSAR literature consensus for tropical AOIs |

## 15.4 Output schema

| File | Format | Size | Content |
|---|---|---|---|
| `displacement/goldstein/trend_phase.nc` | NetCDF | ~40 MB | Gaussian-filtered long-wavelength phase per pair |
| `displacement/goldstein/_checkpoint_detrended.nc` | NetCDF | **~5.7 GB** | full (145, ny, nx) detrended stack; **lazy disk-backed for lstsq input** |
| `displacement/goldstein/displacement_timeseries.nc` | NetCDF | ~1.2 GB | (date, y, x) cumulative LOS displacement in mm, 33 dates relative to 2025-02-25 master |
| `displacement/goldstein/pairs_quality.csv` | CSV | < 1 MB | per-pair stddev (used by Step 16 for pair selection) |

## 15.5 Figures

| Fig | Source cell | Filename |
|---|---|---|
| 11 | Pechnikov cell 81 | `sbas_trend_grid.png` |
| 12 | Pechnikov cell 82 | `sbas_phase_minus_trend_grid.png` |
| 17 | Pechnikov cell 94 | `sbas_displacement_grid.png` (every 3rd date) |

## 15.6 The four mandatory v1 quirks

This step accumulated more workarounds than any other v1 step. **Each
of the four below is non-negotiable for v2** — losing any one of them
will cause silent OOM, silent NaN, or a `KeyError`.

### A. scipy.gaussian_filter (NOT sbas.gaussian)

```python
# ❌ DOES NOT WORK on Foumban stack:
trend = sbas.gaussian(unwrap.phase, wavelength=10000)
# Raises: "depth > chunksize" silently after ~minute of compute.
# Root cause: sbas.gaussian uses Dask map_overlap with depth=1000 (px)
# on chunks of size 512; depth > chunksize is unsupported.

# ✅ WORKS — in-memory, per-pair loop:
trend = scipy.ndimage.gaussian_filter(phase, sigma=200)
```

### B. Per-pair stddev INSIDE the detrend loop

```python
# ❌ OOMs the 13.65 GiB ceiling:
detrended_full = unwrap.phase - trend_phase             # (145, ny, nx)
stddev = np.nanstd(detrended_full, axis=(1, 2))         # creates float64 copy → +5.8 GB

# ✅ WORKS — accumulate per pair as we go:
stddev_per_pair = []
for pair_idx in range(...):
    detrended = phase - trend
    stddev_per_pair.append(float(np.nanstd(detrended)))
```

### C. Lazy disk-backed Dask DataArray for `lstsq` input

```python
# ❌ OOMs in graph construction (numpy-backed):
displacement = sbas.lstsq(detrended, corr_sbas)
# numpy graph materialises ~1.91 GB at every chunk boundary

# ✅ WORKS — disk-backed → graph references file pages, not memory:
detrended.to_netcdf('_checkpoint_detrended.nc', encoding={'phase': {'chunksizes': (1, 512, 512)}})
detrended_lazy = xr.open_dataarray('_checkpoint_detrended.nc',
                                    chunks={'pair': 1, 'y': 512, 'x': 512})
displacement = sbas.lstsq(detrended_lazy, corr_sbas)
```

### D. ref/rep aux coords on the stack subset

```python
# ❌ KeyError 'ref' inside Stack.lstsq → Stack.get_pairs:
displacement = sbas.lstsq(detrended_lazy.sel(pair=pairs_best.pair.values),
                           corr_sbas.sel(pair=pairs_best.pair.values))

# ✅ WORKS — re-attach the aux coords after the .sel:
sub = detrended_lazy.sel(pair=pairs_best.pair.values)
sub = sub.assign_coords(ref=('pair', pairs_best.ref.values),
                         rep=('pair', pairs_best.rep.values))
displacement = sbas.lstsq(sub, corr_sub)
```

## 15.7 Memory budget (peak)

| Operation | Peak RAM | Mitigation |
|---|---|---|
| scipy.gaussian_filter per-pair loop | ~0.5 GiB | one pair at a time |
| Detrended-stack write to NetCDF | ~3 GiB | chunked write |
| sbas.lstsq with disk-backed input | ~6 GiB | Dask streams pages from `_checkpoint_detrended.nc` |
| los_displacement_mm | ~2 GiB | element-wise, broadcasts over pair axis |
| **Aggregate peak** | **~10 GiB** | leaves ~3.65 GiB headroom on the 13.65 GiB ceiling |

If `coarsen=12` (Step 9) is changed to `coarsen=8`, the multi-looked
grid grows by 2.25× and Step 15 OOMs. **Do not change `coarsen` without
also revisiting this budget.**

## 15.8 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use `sbas.gaussian()` for detrend | scipy.ndimage.gaussian_filter (see A above) |
| Compute per-pair stddev after the detrend loop | Accumulate inside (see B above) |
| Pass numpy-backed DataArray to `Stack.lstsq` | Use lazy disk-backed Dask DataArray (see C above) |
| Forget ref/rep aux coords on the masked subset | Re-attach via `assign_coords` after `.sel()` (see D above) |
| Skip the checkpoint file (try to compute trend + detrend + lstsq in one pass) | The checkpoint is mandatory; without it the lstsq input materialises in memory |
| Delete `_checkpoint_detrended.nc` before Step 16 finishes | Step 16 may re-derive pair-quality metrics from it; keep until export complete |
| Import matplotlib before lstsq materialises | Same Windows joblib-loky hang as Step 9; write `.done` before any matplotlib import |

## 15.9 Validation gates

- `_checkpoint_detrended.nc` exists with size ~5.5–6.0 GB.
- `displacement_timeseries.nc` opens with `xr.open_dataarray` and has
  shape `(33, ny, nx)`.
- `pairs_quality.csv` has 145 rows.
- Per-pair stddev distribution: median in [0.8, 1.6] rad,
  90th-percentile < 3 rad. Larger values indicate noisy unwrapping.
- All three figures (11, 12, 17) exist.
- No memory errors in the log; peak RAM < 11 GiB during the run.

## 15.10 Notebook conventions

`notebooks/13_inversion.ipynb`:

- Autoreload boilerplate.
- Cell 1: load Step 14 outputs.
- Cell 2: detrend loop + per-pair stddev + checkpoint write.
- Cell 3: load checkpoint as lazy Dask, attach ref/rep coords, run
  `Stack.lstsq` + `los_displacement_mm`, save displacement NetCDF.
- Cell 4: write `.done`, import matplotlib, render figs 11, 12, 17.
- Print summary: stddev histogram, displacement min/max/mean.

---

*Next:* [Step 16 — SBAS velocity (linear + STL)](spec_step16_velocity.md)
