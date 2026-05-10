# Spec Step 12 — Multi-look + Goldstein Filter (Pass A) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/goldstein.py` (called from `notebooks/10_goldstein.ipynb`)

For each of the 145 pairs from Step 10, computes the multi-looked
phase difference and correlation at 200 m wavelength with **PSF-weighted
multi-look** (new vs v1, mandatory in v2), then applies the AP-Goldstein
adaptive phase filter with `patch_size=16`. Materialises both filtered
phase and correlation to disk for Step 14 (SNAPHU). Renders figs 6
(multi-look phase grid) and 7 (multi-look correlation grid).

---

## 12.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | preprocessed stack (Step 9), `interferograms/pairs_list.csv` (Step 10), `interferograms/psf/psfunction.nc` (Step 11) |
| Outputs | `interferograms/goldstein/intf_sbas.zarr` (filtered phase + correlation cube), `interferograms/goldstein/filter_report.json`, `interferograms/goldstein/quality_metrics.csv`, figs 6 (`mlook_phase_grid.png`) and 7 (`mlook_correlation_grid.png`) |
| Wall-clock | ~34 min (queue=4, 8 cores) for 145 pairs |
| Memory | peak ~9 GiB (workers + Dask + materialisation) |
| Disk | ~5 GB Zarr cube |

## 12.2 Algorithm

```python
import numpy as np
import xarray as xr
from pygmtsar import Stack

sbas = Stack(WORKDIR).set_reference(REFERENCE)
baseline_pairs = pd.read_csv('interferograms/pairs_list.csv')
psfunction = xr.open_dataarray('interferograms/psf/psfunction.nc')

# 1. Resolve pairs + dates
pairs, dates = sbas.get_pairs(baseline_pairs, dates=True)

# 2. Load Sentinel-1 SLC stack (lazy)
data = sbas.open_data(dates)

# 3. Multi-look INTENSITY (Pechnikov cell 66, line 1)
intensity = sbas.multilooking(
    np.square(np.abs(data)),
    wavelength=multilook.wavelength_m,         # 200
    coarsen=multilook.coarsen,                 # (1, 4)
)

# 4. Phase difference WITH topographic correction
phase = sbas.phasediff(pairs, data)

# 5. Multi-look PHASE — PSF-WEIGHTED (the v2 change)
phase = sbas.multilooking(
    phase,
    weight=psfunction,                          # ← KEY DIFFERENCE FROM v1
    wavelength=multilook.wavelength_m,         # 200
    coarsen=multilook.coarsen,                 # (1, 4)
)

# 6. Correlation
corr = sbas.correlation(phase, intensity)

# 7. Convert complex phase difference to real interferogram (rad)
intf = sbas.interferogram(phase)

# 8. APPLY Goldstein adaptive filter (Chi 2021)
intf_filtered = sbas.goldstein(
    intf,
    patch_size=goldstein.patch_size,           # 16
    alpha_mode=goldstein.alpha_mode,           # 'adaptive'
    queue=multilook.queue,                     # 4 (NOT 20 — v1 OOM finding)
)

# 9. Materialise to disk for Step 14 to consume
ds = sbas.sync_cube(
    xr.merge([intf_filtered, corr]),
    'intf_sbas',
)
intf_sbas = ds.phase
corr_sbas = ds.correlation

# 10. Quality metrics + reports
write_quality_metrics(intf_sbas, corr_sbas, 'interferograms/goldstein/quality_metrics.csv')
write_filter_report(...,                      'interferograms/goldstein/filter_report.json')

# 11. Visualisation (after .done marker)
write_done('interferograms/goldstein/log/goldstein.done')
import matplotlib.pyplot as plt
render_phase_grid(intf_sbas[:8],   'interferograms/goldstein/mlook_phase_grid.png')        # fig 6
render_corr_grid (corr_sbas[:8],   'interferograms/goldstein/mlook_correlation_grid.png')  # fig 7
```

The PSF-weighted multilook is the **single most important v2 change**
from v1: stable-scatterer pixels contribute more to each multi-looked
output pixel than decorrelated pixels. Expected effect on Foumban:
sharper velocity gradients across built-up surfaces and exposed bedrock
without changing decorrelated vegetated areas.

## 12.3 Authoritative parameters

```yaml
multilook:
  wavelength_m:    200          # Gaussian cut-off; output ~50 m posting after coarsen
  coarsen:         [1, 4]       # [azimuth, range] decimation
  queue:           4            # PyGMTSAR worker queue depth — NOT 20 (v1 OOM)

goldstein:
  patch_size:      16           # FFT patch size (8/16/32/64 valid; 16 matches Foumban reference)
  alpha_mode:      "adaptive"   # AP-Goldstein (Chi 2021): α adapts to local correlation
  alpha_fixed:     0.5          # used only if alpha_mode == "fixed"
```

| Parameter | Value | Why |
|---|---|---|
| `multilook.wavelength_m` | 200 | suppresses speckle while preserving sub-100-m subsidence patterns; Pechnikov default |
| `multilook.coarsen` | (1, 4) | [azimuth, range] decimation; output ~50 m posting in geo-coords |
| `multilook.queue` | **4** | NOT 20. With 13.65 GiB RAM each worker uses ~1.5 GiB; queue=20 oversubscribes and OOMs (v1 finding 2026-05-08) |
| `goldstein.patch_size` | 16 | matches the PyGMTSAR Foumban-class reference notebook; 8 is over-aggressive on noisy pairs, 32 blurs the failure scarp at Njintout |
| `goldstein.alpha_mode` | adaptive | AP-Goldstein (Chi 2021): α derived from local fringe density; better than fixed α=0.5 over heterogeneous terrain |

## 12.4 Output schema

### `interferograms/goldstein/intf_sbas.zarr`

```
intf_sbas/
├── .zgroup
├── phase/         ← xarray.DataArray (pair, y, x), float32, radians
└── correlation/   ← xarray.DataArray (pair, y, x), float32, [0, 1]
```

`pair` coordinate is a 1-D string array of `<ref>_<rep>` IDs from
Step 10's `pair` column.

### `interferograms/goldstein/quality_metrics.csv`

One row per pair:

```
pair, mean_correlation, median_correlation, finite_pct,
mean_phase_rad, std_phase_rad, n_pixels
```

### `interferograms/goldstein/filter_report.json`

```json
{
  "n_pairs":         145,
  "wavelength_m":    200,
  "coarsen":         [1, 4],
  "queue":           4,
  "patch_size":      16,
  "alpha_mode":      "adaptive",
  "psf_weighted":    true,
  "wallclock_min":   34.3,
  "memory_peak_gib": 8.7
}
```

## 12.5 Figs 6 + 7 (Pechnikov cells 68, 69)

```python
# fig 6 — multi-look phase grid (8 pairs)
fg = intf_sbas[:8].plot.imshow(
    col='pair', col_wrap=4, size=4, aspect=1.2,
    vmin=-np.pi, vmax=np.pi, cmap='gist_rainbow_r',
)
fg.fig.suptitle('Multi-Look Phase, [rad]', y=1.05, fontsize=24)
plt.savefig('interferograms/goldstein/mlook_phase_grid.png', dpi=300, bbox_inches='tight')

# fig 7 — multi-look correlation grid (8 pairs)
fg = corr_sbas[:8].plot.imshow(
    col='pair', col_wrap=4, size=4, aspect=1.2,
    clim=(0, 0.8), cmap='gray',
)
fg.fig.suptitle('Multi-Look Correlation', y=1.05, fontsize=24)
plt.savefig('interferograms/goldstein/mlook_correlation_grid.png', dpi=300, bbox_inches='tight')
```

The 8-pair limit is for figure readability; the underlying cube has
all 145 pairs available.

## 12.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Omit `weight=psfunction` in `multilooking(phase, ...)` | **Mandatory in v2.** Without it, the result reverts to v1 behaviour |
| Use `queue=20` because Pechnikov used it on Colab | Colab has different RAM; this 13.65 GiB workstation OOMs at queue ≥ 12. **queue=4 is the validated value** |
| Skip the `sync_cube` call | The phase + correlation are lazy Dask graphs until materialised; subsequent steps re-compute them every time without `sync_cube` (slow + non-deterministic) |
| Apply Goldstein to the un-filtered phase | Order matters: phasediff → multilooking → goldstein. Reversing breaks the AP-Goldstein α adaptation, which uses local correlation |
| Use `alpha_mode='fixed'` with `alpha_fixed=0.5` | The fixed value over-smooths low-correlation pairs and under-smooths high-correlation ones; adaptive is strictly better |
| Import matplotlib before `sync_cube` finishes | The Dask materialisation uses joblib-loky internally; matplotlib import after a loky pool hangs silently on Windows. Write `.done` first |
| Re-apply Goldstein to already-filtered output | `intf_sbas` is the filtered output; passing it through `goldstein` again over-smooths and destroys phase-fringe density |

## 12.7 Validation gates

- `interferograms/goldstein/intf_sbas.zarr` opens with
  `xr.open_zarr(...)` and has shape `(145, ny, nx)`.
- `quality_metrics.csv` has 145 rows.
- Mean correlation across all pairs ≥ **0.10** (acceptable for tropical
  AOI; pairs with mean γ < 0.05 are flagged for Step 16 quality
  filtering).
- `filter_report.json::psf_weighted == true` (audit trail confirms
  the v2 change).
- Wall-clock ~34 ± 5 min (queue=4, 8 cores) for 145 pairs.
- Figs 6 and 7 exist and are non-empty.

## 12.8 Notebook conventions

`notebooks/10_goldstein.ipynb`:

- Autoreload boilerplate.
- Run multi-look + Goldstein in one cell.
- After `sync_cube`, write `.done` marker, then display figs 6 and 7
  inline.
- Print summary: per-pair mean γ histogram, top-10 high-γ pairs, top-10
  low-γ pairs.

---

*Next:* [Step 13 — Restormer filter (Pass B, deferred)](spec_step13_restormer.md) → currently a placeholder; pipeline proceeds to [Step 14 — SNAPHU unwrapping](spec_step14_snaphu.md)
