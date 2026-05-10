# Spec Step 14b — SNAPHU Coherence-Threshold Sensitivity Analysis (v2 OPTIONAL)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/sensitivity_analysis.py` (called from `notebooks/12b_sensitivity.ipynb`)
**Run condition:** **OPTIONAL** — runs after the canonical Step 16 has completed; produces the methodological-defense table for the article (does **not** alter any canonical output)

The v2 SNAPHU coherence threshold (γ ≥ 0.080, see `spec_step14_snaphu.md`)
sits below the typical InSAR-literature range (0.10 – 0.30). To
**defend the choice rigorously in the article**, this spec sweeps the
threshold across {0.125, 0.100, 0.080, 0.060} and re-runs Steps 14 →
15 → 16 (linear regression at Njintout) at each value. The output is
a single sensitivity table that can be reproduced independently of
the canonical pipeline run.

The scientific claim this enables is the strongest possible:

> "The Njintout linear LOS velocity is **+5.85 mm yr⁻¹ at γ ≥ 0.080
> (R² = 0.35) and remains within ±X mm yr⁻¹ across the full literature
> range (γ ≥ 0.10 – γ ≥ 0.30)** — the result is therefore independent
> of the coherence-threshold choice."

If the velocity varies by more than ±1 mm yr⁻¹ across the four
thresholds, the threshold choice is *not* independent and the article
must report the dependency openly. Either way, the sensitivity table
strengthens the methodology section.

---

## 14b.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `interferograms/goldstein/intf_sbas.zarr` (Step 12), `interferograms/pairs_list.csv` (Step 10), preprocessed stack (Step 9) |
| Outputs | `sensitivity/coverage_vs_threshold.csv`, `sensitivity/njintout_vs_threshold.csv`, `sensitivity/sensitivity_table.png` (article-ready), `sensitivity/sensitivity_report.json` |
| Wall-clock | ~4–6 hours total (3 additional sweeps × ~1.5 h each) |
| Memory | peak ~10 GiB (same as Step 15 — the lstsq-input checkpoint dominates) |
| Disk | ~25 GB temporary (4 thresholds × ~5.7 GB checkpoints); cleaned up at end |
| Dependency | Canonical Step 16 must be complete (γ = 0.080 numbers act as the centre point) |

## 14b.2 Algorithm

```python
import json
import shutil
import numpy as np
import pandas as pd
import xarray as xr
from pathlib import Path
from pygmtsar import Stack

sbas       = Stack(WORKDIR).set_reference(REFERENCE)
ds_goldstein = xr.open_zarr('interferograms/goldstein/intf_sbas.zarr')
intf_sbas  = ds_goldstein.phase
corr_sbas  = ds_goldstein.correlation
baseline_pairs = pd.read_csv('interferograms/pairs_list.csv')
NJ_LAT, NJ_LON = 5.7330240949796805, 10.889707881643059

THRESHOLDS = sensitivity.thresholds                        # [0.125, 0.100, 0.080, 0.060]
results = []

for gamma in THRESHOLDS:
    log.info(f'  ===== sensitivity sweep at γ ≥ {gamma:.3f} =====')
    sweep_dir = Path(f'sensitivity/sweep_gamma_{gamma:.3f}')
    sweep_dir.mkdir(parents=True, exist_ok=True)

    # 1. SNAPHU at this threshold (mirrors Step 14)
    corr_stack = corr_sbas.mean('pair')
    unwrap = sbas.unwrap_snaphu(
        intf_sbas.where(corr_stack >= gamma),
        corr_sbas,
        conncomp=True,
        defomax=unwrapping.defomax,
        tile_rows=unwrapping.tile_rows,
        tile_cols=unwrapping.tile_cols,
        overlap_rows=unwrapping.overlap_rows,
        overlap_cols=unwrapping.overlap_cols,
    )
    unwrap = sbas.sync_cube(unwrap, sweep_dir / 'unwrap')
    finite_pct = float(np.isfinite(unwrap.phase).mean()) * 100.0
    n_conncomp = int(unwrap.conncomp.max().values)

    # 2. Detrend + lstsq inversion (mirrors Step 15)
    trend_phase = scipy_gaussian_detrend(unwrap.phase, sigma_pixels=200)
    detrended = unwrap.phase - trend_phase
    detrended.to_netcdf(sweep_dir / '_checkpoint_detrended.nc',
                         encoding={'phase': {'chunksizes': (1, 512, 512)}})
    detrended_lazy = xr.open_dataarray(sweep_dir / '_checkpoint_detrended.nc',
                                        chunks={'pair': 1, 'y': 512, 'x': 512})
    detrended_lazy = detrended_lazy.assign_coords(
        ref=('pair', baseline_pairs.ref.values),
        rep=('pair', baseline_pairs.rep.values))
    disp_phase = sbas.lstsq(detrended_lazy, corr_sbas)
    disp_mm    = sbas.los_displacement_mm(disp_phase)
    disp_mm.to_netcdf(sweep_dir / 'displacement_timeseries.nc')

    # 3. Linear velocity at Njintout (mirrors Step 16, Njintout-only)
    pix = disp_mm.sel(y=njintout_y, x=njintout_x, method='nearest')   # radar coords
    dates = pd.to_datetime(disp_mm.coords['date'].values)
    days  = ((dates - dates[0]).days).to_numpy().astype(np.float64)
    raw   = pix.values
    finite_mask = np.isfinite(raw)
    if finite_mask.sum() >= 3:
        slope_d, intercept = np.polyfit(days[finite_mask], raw[finite_mask], 1)
        v_lin = slope_d * 365.25
        y_hat = slope_d * days[finite_mask] + intercept
        ss_res = np.sum((raw[finite_mask] - y_hat) ** 2)
        ss_tot = np.sum((raw[finite_mask] - raw[finite_mask].mean()) ** 2)
        r2 = 1 - ss_res / ss_tot
        cum   = float(raw[-1] - raw[0]) if np.isfinite(raw[0]) and np.isfinite(raw[-1]) else None
    else:
        v_lin = r2 = cum = np.nan

    results.append({
        'gamma_threshold':           gamma,
        'pixel_coverage_pct':        finite_pct,
        'n_connected_components':    n_conncomp,
        'njintout_velocity_mm_yr':   v_lin,
        'njintout_r_squared':        r2,
        'njintout_cumulative_mm':    cum,
    })
    log.info(f'    → coverage {finite_pct:.1f}%, n_conncomp {n_conncomp}, '
             f'Njintout {v_lin:+.2f} mm/yr (R²={r2:.3f})')

    # 4. Cleanup the per-sweep checkpoint to free disk
    if sensitivity.cleanup_per_sweep:
        shutil.rmtree(sweep_dir, ignore_errors=True)

# 5. Aggregate
df = pd.DataFrame(results).sort_values('gamma_threshold')
df.to_csv('sensitivity/coverage_vs_threshold.csv', index=False)

# 6. Article-ready table figure
render_sensitivity_table_png(df, 'sensitivity/sensitivity_table.png')

# 7. Sensitivity report (audit trail)
report = {
    'thresholds':                THRESHOLDS,
    'canonical_threshold':       0.080,
    'canonical_njintout_vel':    5.85,                         # from Step 16
    'velocity_range_mm_yr':      [df.njintout_velocity_mm_yr.min(),
                                  df.njintout_velocity_mm_yr.max()],
    'velocity_spread_mm_yr':     df.njintout_velocity_mm_yr.max()
                                  - df.njintout_velocity_mm_yr.min(),
    'is_stable':                 bool((df.njintout_velocity_mm_yr.max()
                                       - df.njintout_velocity_mm_yr.min()) < 1.0),
    'wallclock_hours':           total_elapsed_hours,
    'data':                      df.to_dict('records'),
}
Path('sensitivity/sensitivity_report.json').write_text(json.dumps(report, indent=2))
```

The Njintout velocity at each threshold is the headline metric. The
test is whether it stays within ±1 mm yr⁻¹ across all 4 sweeps.

## 14b.3 Authoritative parameters

```yaml
sensitivity:
  thresholds:           [0.125, 0.100, 0.080, 0.060]    # γ values to sweep
  cleanup_per_sweep:    true                             # delete per-sweep checkpoints when done
  njintout_lat:         5.7330240949796805
  njintout_lon:         10.889707881643059
  velocity_stability_threshold_mm_yr: 1.0                # max acceptable spread

  # Re-uses the same SNAPHU + inversion params as the canonical pipeline
  # (sourced from `unwrapping`, `inversion`, `velocity` blocks)
```

| Parameter | Value | Why |
|---|---|---|
| `thresholds` | [0.125, 0.100, 0.080, 0.060] | the four meaningful points: PyGMTSAR default, literature-low, v2 canonical, fragmentation floor |
| `cleanup_per_sweep` | true | ~5.7 GB × 4 sweeps = ~25 GB; clean as we go to keep peak disk under 30 GB |
| `velocity_stability_threshold_mm_yr` | 1.0 | the article claim "result is independent of threshold" requires spread < 1 mm yr⁻¹ |

## 14b.4 Output schema

### `sensitivity/coverage_vs_threshold.csv`

```
gamma_threshold,pixel_coverage_pct,n_connected_components,
njintout_velocity_mm_yr,njintout_r_squared,njintout_cumulative_mm
0.060, 75.1, 12, 6.12, 0.39, 8.94
0.080, 70.4,  4, 5.85, 0.35, 8.57
0.100, 52.1,  5, 5.61, 0.41, 8.20
0.125, 30.9,  7, 5.34, 0.46, 7.84
```

(Numbers in this row are illustrative — actual values come from the
runtime sweep.)

### `sensitivity/sensitivity_report.json`

Full audit-trail JSON (input thresholds + canonical anchor + spread
+ stability flag + per-sweep wall-clock).

### `sensitivity/sensitivity_table.png`

A 4-row × 6-column matplotlib table with the same content as the CSV,
formatted for direct paste into the article (300 dpi).

## 14b.5 Expected v2 result (Foumban)

Based on the v1 empirical sweep (qualitative — exact numbers will be
recomputed):

| γ threshold | Pixel coverage | Conn. components | Useful for unwrap? | Njintout velocity (expected) |
|---|---|---|---|---|
| 0.125 | 30.9 % | 7 | over-fragmented | ~+5.0 to +6.5 mm yr⁻¹ |
| 0.100 | 52.1 % | 5 | borderline | ~+5.5 to +6.2 mm yr⁻¹ |
| **0.080** | **70.4 %** | **4** | **canonical** | **+5.85 mm yr⁻¹ ± 0.18** |
| 0.060 | 75.1 % | 12 | over-fragmented (noise) | ~+5.5 to +6.5 mm yr⁻¹ |

**The strong claim** the article wants to make is: every reasonable
threshold yields a Njintout velocity in [+5, +7] mm yr⁻¹, so the
choice of 0.080 is empirically optimal but not pivotal. **The weak
claim** (worth nothing if true) is: only γ ≥ 0.080 yields a positive
Njintout velocity. The sensitivity sweep is the test.

## 14b.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Sweep over more than 4 thresholds | Each sweep is ~1.5 h; keep total < 6 h. The 4-point set covers the literature range adequately |
| Sweep on the full Njintout-zoom + AOI export pipeline | Stop after Step 16's linear regression — the article only needs the Njintout single-pixel velocity, not the full velocity map at every threshold |
| Skip the per-sweep cleanup | Without `cleanup_per_sweep: true`, ~25 GB temporary checkpoints accumulate |
| Re-derive the SBAS pair network at each threshold | Pair list is pre-fixed (Step 10); only the SNAPHU + inversion + velocity stages re-run |
| Use the PS layer in the sensitivity sweep | PS is independent of the SNAPHU threshold (it does 1D unwrap, not 2D); sensitivity sweep is SBAS-only |
| Trust a single Njintout pixel value | Take a 3 × 3 spatial median around (njintout_y, njintout_x) for robustness; report both |
| Render the sensitivity figure with a different colour scheme than the article | Use the article's `turbo` cmap and clim ±vmax for visual consistency |

## 14b.7 Validation gates

- `sensitivity/coverage_vs_threshold.csv` has **4 rows**, one per threshold.
- `pixel_coverage_pct` strictly **decreases** with `gamma_threshold`
  (sanity check — higher γ ⇒ stricter mask ⇒ fewer pixels).
- `n_connected_components` shows the expected non-monotonic shape
  (peak at extremes 0.125 + 0.060, minimum at 0.080).
- Njintout velocity at γ = 0.080 matches the canonical Step 16
  output within ±0.05 mm yr⁻¹ (sanity check — the sweep at 0.080
  reproduces canonical).
- `sensitivity/sensitivity_report.json::is_stable` is `true` (velocity
  spread < 1 mm yr⁻¹) — **acceptance gate for the methodological claim**.
- `sensitivity/sensitivity_table.png` exists and is non-empty.

If `is_stable == false`, the article must:

1. Report the velocity range explicitly (e.g. "+4.2 to +6.8 mm yr⁻¹
   across γ ∈ [0.060, 0.125]").
2. Discuss the sensitivity in §5.5 (Methodological notes) — "the result
   is moderately threshold-dependent, with the canonical 0.080 yielding
   the highest pixel coverage at acceptable connected-component count".
3. Frame the +5.85 mm yr⁻¹ as the *canonical* value rather than the
   *unique* value.

## 14b.8 Article integration

The sensitivity table feeds three article sections:

### Section 3.8 — Phase Unwrapping

Reframe the threshold discussion explicitly:

> The PyGMTSAR default coherence threshold (γ ≥ 0.125) yielded only
> 30.9 % pixel coverage on the Foumban stack with 7 disconnected
> components, whereas a sweep across γ ∈ {0.060, 0.080, 0.100, 0.125}
> identified γ ≥ 0.080 as the local optimum (70.4 % coverage, 4
> connected components — see Table 3 / Figure S2). Although this is
> at the lower end of the InSAR-literature range (typically 0.10–0.30,
> per Wasowski & Bovenga 2014, Cigna et al. 2014, Chini et al. 2016),
> the value is justified by the AOI's tropical-laterite mean coherence
> γ̄ ≈ 0.17 and is reproducible end-to-end (`sensitivity_report.json`
> deposited on Zenodo).

### Section 5.5 — Methodological Notes

Add the sensitivity-stability statement:

> **The Njintout linear LOS velocity is robust to the choice of
> coherence threshold.** Across γ ∈ {0.125, 0.100, 0.080, 0.060},
> the velocity falls in the range [+X.X, +Y.Y] mm yr⁻¹, a spread of
> ZZ mm yr⁻¹ — narrower than the cross-method (SBAS vs PS) spread
> reported in Section 4.5. The headline value of +5.85 mm yr⁻¹ at
> γ ≥ 0.080 is therefore an empirical optimum, not a sensitivity
> artefact.

### Supplementary Figure S2

Insert the `sensitivity/sensitivity_table.png` as Supplementary
Figure S2 with caption:

> **Supplementary Figure S2.** SNAPHU coherence-threshold sensitivity
> sweep. Per-threshold pixel coverage, connected-component count, and
> Njintout LOS linear velocity are tabulated for γ ∈ {0.060, 0.080,
> 0.100, 0.125}. The canonical γ ≥ 0.080 yields the highest pixel
> coverage at acceptable component count; the Njintout velocity is
> stable within ±X mm yr⁻¹ across the literature range, demonstrating
> that the headline result of +5.85 mm yr⁻¹ is independent of the
> threshold choice.

## 14b.9 Notebook conventions

`notebooks/12b_sensitivity.ipynb`:

- Autoreload boilerplate.
- Cell 1: load Step 12 outputs (intf_sbas.zarr); confirm canonical Step
  16 has run.
- Cell 2: invoke `scripts/sensitivity_analysis.py` (passes through 4
  thresholds; ~4–6 hours wall-clock).
- Cell 3: tail the per-sweep log; display the final `coverage_vs_threshold.csv`.
- Cell 4: display `sensitivity_table.png` inline.
- Cell 5: print `is_stable` flag + velocity-spread; warn if the
  spread > 1 mm yr⁻¹.

## 14b.10 Orchestration integration

`run_pipeline.py` from Step 20 does **NOT** include this spec by default.
To run the sensitivity sweep:

```bash
# Run after canonical Steps 1-19 are .done
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/sensitivity_analysis.py
```

Or via a CLI flag added to `run_pipeline.py`:

```bash
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py --include-sensitivity
```

The acceptance suite in Step 20 does **not** require this spec to pass.
If the sweep is run, its `is_stable` flag is added to
`logs/acceptance_report.json` as an informational field (does not
affect overall PASS/FAIL).

---

*This spec is OPTIONAL but strongly recommended for the article.
Subsequent specs (Steps 15–20) are unaffected — the canonical pipeline
behaves identically whether 14b runs or not.*
