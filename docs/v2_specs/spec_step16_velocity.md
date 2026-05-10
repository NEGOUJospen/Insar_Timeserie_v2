# Spec Step 16 — SBAS Velocity (Linear + STL) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/velocity.py` (called from `notebooks/14_velocity.ipynb`)

Two complementary velocity estimators on the displacement time series
from Step 15:

1. **Linear** — NaN-aware closed-form OLS slope on
   `days_since_first_date` → mm yr⁻¹ + R²
2. **STL** — per-pixel joblib-parallel Cleveland (1990) decomposition
   into trend + seasonal + residual; trend slope as velocity

Includes the pair-quality filter (`sbas_pairs_covering` + retroactive
`sbas_pairs_limit`) that drops the v2 stack from 33 to 29 dates and
145 to ~110 pairs. Renders figs 13, 14, 15, 16, 18, 19. Headline
acceptance: **+5.85 mm yr⁻¹ at Njintout (R² = 0.35)**.

---

## 16.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `displacement/goldstein/displacement_timeseries.nc` (Step 15), `displacement/goldstein/pairs_quality.csv`, `_checkpoint_detrended.nc` (for retroactive pair-best subset) |
| Outputs | `velocity/goldstein/velocity_linear.nc` (mm/yr + R²), `velocity/goldstein/velocity_stl.nc`, `velocity/goldstein/stl_decomposition.nc`, `velocity/goldstein/velocity_stats.csv`, `velocity/goldstein/velocity_quality.csv`, figs 13 (`sbas_pairs_quality.png`), 14 (`baseline_graph_best.png`), 15 (`best_sbas_phase_minus_trend_grid.png`), 16 (`best_sbas_conncomp_grid.png`), 18 (`sbas_velocity_2panel.png`), 19 (`sbas_poi_timeseries.png`) |
| Wall-clock | ~30–60 min (STL is the bottleneck — 8-core parallel) |
| Memory | peak ~7 GiB |
| Disk | velocity NetCDFs ~250 MB; STL decomposition ~3.5 GB |

## 16.2 Algorithm — pair-quality filter (16.2.1) + linear fit (16.2.2) + STL (16.2.3)

### 16.2.1 Pair-quality filter (Pechnikov cells 86–90)

```python
import pandas as pd
from pygmtsar import Stack

sbas = Stack(WORKDIR).set_reference(REFERENCE)
pairs_quality = pd.read_csv('displacement/goldstein/pairs_quality.csv')

# 1. Sort pairs by stddev (ascending = highest quality first)
# 2. Keep only the 2 best pairs per date (greedy covering)
pairs_best = sbas.sbas_pairs_covering(
    pairs_quality,
    column='stddev',
    limit=inversion.pair_quality_limit,                  # 2
)
# 3. Drop dates participating in fewer than 2 best pairs
pairs_best = sbas.sbas_pairs_limit(
    pairs_best,
    limit=inversion.pair_quality_limit,                  # 2
    iterations=inversion.pair_quality_iterations,        # 2
)
print(f'  best pairs: {len(pairs_best)} / {len(pairs_quality)}')
print(f'  best dates: {len(set(pairs_best.ref) | set(pairs_best.rep))}')

# Render fig 13 (Pechnikov cell 87) — pairs quality scatter
render_pairs_quality(pairs_quality, pairs_best,
                     'velocity/goldstein/sbas_pairs_quality.png')
# Render fig 14 (Pechnikov cell 88) — baseline graph of BEST pairs
render_baseline_graph(pairs_best, sbas.reference,
                      'velocity/goldstein/baseline_graph_best.png')
```

### 16.2.2 Linear regression — NaN-aware closed-form OLS (NOT xr.polyfit)

```python
disp = xr.open_dataarray('displacement/goldstein/displacement_timeseries.nc')

# 1. Encode time as days-since-first-date (float64) — NOT datetime64
#
# v1 finding: xr.polyfit on datetime64[ns] internally fits
# nanoseconds-since-epoch (~10^18). Slopes overflow / underflow.
dates = pd.to_datetime(disp.coords['date'].values)
days  = ((dates - dates[0]).days).to_numpy().astype(np.float64)

# 2. NaN-aware closed-form OLS — vectorised over (y, x)
n           = (~np.isnan(disp)).sum('date')
sum_x       = days[None, None, :].repeat(...).where(~np.isnan(disp)).sum('date')
sum_y       = disp.fillna(0).sum('date')
sum_x2      = ...
sum_xy      = ...
slope_per_day = (n * sum_xy - sum_x * sum_y) / (n * sum_x2 - sum_x ** 2)
intercept     = (sum_y - slope_per_day * sum_x) / n

# 3. R² — coefficient of determination
y_hat       = slope_per_day * days[None, None, :] + intercept
ss_res      = ((disp - y_hat) ** 2).sum('date')
ss_tot      = ((disp - disp.mean('date')) ** 2).sum('date')
r_squared   = 1 - ss_res / ss_tot

# 4. Convert mm/day → mm/year and mm/month
velocity_mm_per_year  = slope_per_day * 365.25
velocity_mm_per_month = slope_per_day * 30.4375

ds_linear = xr.Dataset({
    'velocity_mm_per_year':   velocity_mm_per_year,
    'velocity_mm_per_month':  velocity_mm_per_month,
    'r_squared':              r_squared,
    'intercept':              intercept,
})
# h5netcdf bool fix — cast bool attrs/dtypes to int
ds_linear.attrs['stl_robust'] = int(velocity.stl_robust)
ds_linear.to_netcdf('velocity/goldstein/velocity_linear.nc',
                     engine='h5netcdf')
```

### 16.2.3 STL decomposition — per-pixel joblib parallel

```python
from statsmodels.tsa.seasonal import STL
from joblib import Parallel, delayed

def stl_one_pixel(ts: np.ndarray) -> dict:
    """Fit STL on one pixel's time series. Returns trend / seasonal / residual."""
    if (~np.isnan(ts)).sum() < 2 * velocity.stl_period_months:
        return {'trend': np.full_like(ts, np.nan),
                'seasonal': np.full_like(ts, np.nan),
                'residual': np.full_like(ts, np.nan)}
    series = pd.Series(ts).interpolate(method='linear', limit_direction='both')
    res    = STL(series,
                  period=velocity.stl_period_months,                 # 12
                  seasonal=velocity.stl_seasonal_window,              # 7
                  robust=velocity.stl_robust).fit()                   # True
    return {'trend': res.trend.values,
            'seasonal': res.seasonal.values,
            'residual': res.resid.values}

# Parallelise over (y, x) pixels with joblib
results = Parallel(n_jobs=velocity.n_jobs)(                           # 8
    delayed(stl_one_pixel)(disp.isel(y=y, x=x).values)
    for y in range(disp.dims['y'])
    for x in range(disp.dims['x'])
)
# Reshape back to (date, y, x)
trend     = np.array([r['trend']    for r in results]).reshape(...)
seasonal  = np.array([r['seasonal'] for r in results]).reshape(...)
residual  = np.array([r['residual'] for r in results]).reshape(...)

stl_ds = xr.Dataset({
    'trend':    xr.DataArray(trend,    coords=disp.coords, dims=disp.dims),
    'seasonal': xr.DataArray(seasonal, coords=disp.coords, dims=disp.dims),
    'residual': xr.DataArray(residual, coords=disp.coords, dims=disp.dims),
})
stl_ds.to_netcdf('velocity/goldstein/stl_decomposition.nc',
                  engine='h5netcdf')

# STL trend → velocity (linear endpoint slope)
velocity_stl_per_year = (stl_ds.trend.isel(date=-1) - stl_ds.trend.isel(date=0)) / years
xr.Dataset({'velocity_mm_per_year': velocity_stl_per_year}).to_netcdf(
    'velocity/goldstein/velocity_stl.nc', engine='h5netcdf')
```

### 16.2.4 Visualisation (after `.done` marker)

```python
write_done('velocity/goldstein/log/velocity.done')
import matplotlib.pyplot as plt
render_best_phase_minus_trend(...,           'velocity/goldstein/best_sbas_phase_minus_trend_grid.png')   # fig 15
render_best_conncomp(...,                    'velocity/goldstein/best_sbas_conncomp_grid.png')            # fig 16
render_velocity_2panel(velocity_stl,         'velocity/goldstein/sbas_velocity_2panel.png')               # fig 18
render_poi_timeseries(disp, stl_ds, POI, POI0, 'velocity/goldstein/sbas_poi_timeseries.png')              # fig 19
```

## 16.3 Authoritative parameters

```yaml
inversion:
  pair_quality_limit:      2
  pair_quality_iterations: 2

velocity:
  stl_period_months:       12          # annual cycle
  stl_seasonal_window:     7           # LOESS smoothing
  stl_robust:              true        # robust LOESS (downweights outliers)
  r_squared_threshold:     0.7         # "high quality" pixel mask in figs
  n_jobs:                  8           # joblib parallelism
  output_units:            ["mm_per_month", "mm_per_year"]
  passes:                  ["goldstein"]
```

## 16.4 Output schema

| File | Vars | Shape | Notes |
|---|---|---|---|
| `velocity_linear.nc` | `velocity_mm_per_year`, `velocity_mm_per_month`, `r_squared`, `intercept` | (y, x) | NaN-aware OLS |
| `velocity_stl.nc` | `velocity_mm_per_year` | (y, x) | endpoint slope of STL trend |
| `stl_decomposition.nc` | `trend`, `seasonal`, `residual` | (date, y, x) | full STL components |
| `velocity_stats.csv` | per-pixel stats over AOI | rows | min/max/mean/median/percentiles |
| `velocity_quality.csv` | per-R²-threshold pixel counts | rows | 0.3 / 0.5 / 0.7 / 0.9 thresholds |

## 16.5 Expected v2 result (Foumban) — acceptance baseline

| Metric | Expected | Tolerance |
|---|---|---|
| Best pairs after `sbas_pairs_covering` | ~110 | ±10 |
| Best dates after `sbas_pairs_limit` | **29** | exact |
| Pixel coverage at R² ≥ 0.3 | ~49 % | ±2 pp |
| Pixel coverage at R² ≥ 0.5 | ~21 % | ±2 pp |
| Pixel coverage at R² ≥ 0.7 | ~7 % | ±2 pp |
| **Njintout linear LOS velocity** | **+5.85 mm yr⁻¹** | **±0.18 (±3 %)** |
| **Njintout R²** | **0.35** | **±0.05** |
| **Njintout cumulative LOS displacement** | **+8.57 mm** | **±0.26** |
| Four high-R² POIs (one per quadrant) | −28 to −51 mm yr⁻¹ | each ±2 |

**These are the acceptance gates of the entire v2 pipeline against
v1 reproduction.** Step 16 outputs feeding Step 18 (SBAS-vs-PS) and
Step 19 (export) make this the *first* spec where the v1 numerical
result can be verified end-to-end.

## 16.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use `xr.polyfit` on `datetime64[ns]` | NaN-aware closed-form OLS on `days_since_first_date` (float64) |
| Pass `bool` directly into `to_netcdf` attrs | Cast bool → int; h5netcdf rejects bool dtype silently (writes 0 bytes) |
| Use `sbas.stl(disp)` on full stack | OOMs at our ceiling; per-pixel joblib parallel with `n_jobs=8` |
| Set `stl_period_months > n_dates / 2` | STL needs ≥ 2 full periods; with 29 dates, `period=12` is the lower bound of statistical validity (n=29 ≥ 2P=24) — trend remains robust but seasonal is informational |
| Skip the per-pair stddev filter | Without it, noisy pairs leak into the inversion and degrade R² across the AOI |
| Compute STL with `robust=False` | A handful of outlier dates would distort the trend; robust LOESS downweights them |
| Forget `del` discipline after the STL loop | The 145-pair STL outputs are large; `del results` before any matplotlib import to free memory before plotting |
| Import matplotlib before STL completes | Joblib-loky workers + matplotlib after = silent hang on Windows. Write `.done` first |

## 16.7 Validation gates

- `velocity_linear.nc::velocity_mm_per_year.sel(lat=5.7330, lon=10.8897, method='nearest')` returns **+5.85 ± 0.18 mm yr⁻¹**.
- `velocity_linear.nc::r_squared.sel(...)` returns **0.35 ± 0.05** at Njintout.
- `velocity_quality.csv` row for `r_squared_threshold == 0.3` has `pixel_pct ≈ 49 %`.
- All 6 figures (13, 14, 15, 16, 18, 19) exist.
- The four quadrant high-R² POI velocities are in the [−51, −28] mm yr⁻¹ range.

## 16.8 Notebook conventions

`notebooks/14_velocity.ipynb`:

- Autoreload boilerplate.
- Cell 1: pair-quality filter; render fig 13 + fig 14.
- Cell 2: closed-form OLS linear regression; save `velocity_linear.nc`.
- Cell 3: per-pixel STL with `n_jobs=8`; save `stl_decomposition.nc` + `velocity_stl.nc`.
- Cell 4: write `.done` marker, free memory (`del stl_ds`).
- Cell 5: import matplotlib, render figs 15, 16, 18, 19.
- Final cell: print headline numbers (Njintout velocity / R², AOI median).

---

*Next:* [Step 17 — Single-look PS analysis](spec_step17_ps.md)
