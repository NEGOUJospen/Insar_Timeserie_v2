# Spec Step 18 — SBAS vs PS Cross-Comparison (v2 NEW) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/sbas_vs_ps.py` (called from `notebooks/16_sbas_vs_ps.ipynb`)

The **central scientific validation** of v2: a quantitative agreement
test between the SBAS and PS velocity fields over every common AOI
pixel. The result enables the article claim:

> "We detected +5.85 mm yr⁻¹ at the SBAS scale (γ ≥ 0.080, 70 % AOI
> coverage at ~50 m posting) and +X.XX mm yr⁻¹ at the PS scale (γ ≥ 0.6,
> sparse coverage at ~14 m posting), with cross-method correlation
> r = Y."

Renders fig 27 (Pechnikov cell 127 equivalent) and emits a summary JSON
of comparison statistics. Acceptance gate: **Pearson r ≥ 0.7**.

---

## 18.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `velocity/goldstein/velocity_linear.nc` (SBAS, Step 16), `velocity_ps/goldstein/velocity_ps_linear.nc` (PS, Step 17), `aoi/aoi_selected.geojson` (Step 3) |
| Outputs | `velocity_ps/goldstein/sbas_vs_ps_scatter.png` (fig 27), `velocity_ps/goldstein/comparison_stats.json` |
| Wall-clock | ~5–10 min (geocoding both grids + interpolation) |
| Memory | peak ~3 GiB |

## 18.2 Algorithm

```python
import numpy as np
import xarray as xr
import geopandas as gpd
import matplotlib.pyplot as plt
from scipy.stats import pearsonr
from pygmtsar import Stack

sbas       = Stack(WORKDIR).set_reference(REFERENCE)
vel_sbas   = xr.open_dataset('velocity/goldstein/velocity_linear.nc').velocity_mm_per_year
vel_ps     = xr.open_dataset('velocity_ps/goldstein/velocity_ps_linear.nc').velocity_mm_per_year
aoi_gdf    = gpd.read_file('aoi/aoi_selected.geojson')

# 1. Geocode both velocity grids to common WGS84 CRS
#    First attempt: sbas.ra2ll  (simpler if PyGMTSAR's ra2ll bug is fixed)
#    Fall back: scipy.griddata bypass (v1's path)
def geocode(da):
    try:
        return sbas.as_geo(sbas.ra2ll(da))
    except AssertionError as exc:
        log.warning(f'sbas.ra2ll failed ({exc}); falling back to scipy.griddata')
        return geocode_via_scipy_griddata(da, target_resolution_m=50)

vel_sbas_ll = geocode(vel_sbas)        # ~50 m posting
vel_ps_ll   = geocode(vel_ps)          # ~14 m posting

# 2. AOI-clip both
vel_sbas_clip = vel_sbas_ll.rio.clip(aoi_gdf.geometry, aoi_gdf.crs)
vel_ps_clip   = vel_ps_ll.rio.clip(aoi_gdf.geometry, aoi_gdf.crs)

# 3. Interpolate PS onto SBAS grid (nearest neighbour preserves PS sparsity)
vel_ps_on_sbas = vel_ps_clip.interp_like(vel_sbas_clip, method='nearest').values.ravel()
vel_sbas_flat   = vel_sbas_clip.values.ravel()

# 4. NaN-mask common pixels
nanmask = np.isnan(vel_sbas_flat) | np.isnan(vel_ps_on_sbas)
sbas_pts = vel_sbas_flat[~nanmask]
ps_pts   = vel_ps_on_sbas[~nanmask]
print(f'  common pixels: {len(sbas_pts)}')

# 5. Cross-statistics
r, p = pearsonr(sbas_pts, ps_pts)
diff = sbas_pts - ps_pts
stats = {
    'n_common_pixels':       int(len(sbas_pts)),
    'pearson_r':             float(r),
    'pearson_p':             float(p),
    'mean_diff_mm_yr':       float(diff.mean()),
    'median_diff_mm_yr':     float(np.median(diff)),
    'mad_diff_mm_yr':        float(np.median(np.abs(diff - np.median(diff)))),
    'rms_diff_mm_yr':        float(np.sqrt(np.mean(diff ** 2))),
    'sign_agreement_pct':    float(((sbas_pts >= 0) == (ps_pts >= 0)).mean() * 100),
    'sbas_min_max_mm_yr':    [float(sbas_pts.min()), float(sbas_pts.max())],
    'ps_min_max_mm_yr':      [float(ps_pts.min()),   float(ps_pts.max())],
    'velocity_at_njintout': {
        'sbas': float(vel_sbas_clip.sel(lat=POI_LAT, lon=POI_LON, method='nearest').values),
        'ps':   float(vel_ps_clip.sel(lat=POI_LAT,   lon=POI_LON, method='nearest').values),
    },
}
Path('velocity_ps/goldstein/comparison_stats.json').write_text(json.dumps(stats, indent=2))

# 6. RENDER fig 27 (Pechnikov cell 127 — multi-density scatter)
plt.figure(figsize=(12, 4), dpi=300)
plt.scatter(sbas_pts, ps_pts, c='silver', alpha=1.0, s=1)         # background
plt.scatter(sbas_pts, ps_pts, c='b',      alpha=0.1, s=1)         # density layer 1
plt.scatter(sbas_pts, ps_pts, c='g',      alpha=0.1, s=0.1)       # density layer 2
plt.scatter(sbas_pts, ps_pts, c='y',      alpha=0.1, s=0.01)      # density layer 3
# 1:1 reference line
lo, hi = comparison.scatter_xy_range          # [-20, 20] default
plt.plot([lo, hi], [lo, hi], 'k--', lw=1)
plt.xlim(lo, hi); plt.ylim(lo, hi)
plt.xlabel('Velocity SBAS, mm/year', fontsize=16)
plt.ylabel('Velocity PS, mm/year',   fontsize=16)
plt.title(f'Cross-Comparison between SBAS and PS Velocity, '
          f'{date_range[0]:%Y}–{date_range[1]:%Y}\n'
          f'r = {r:.3f}, n = {len(sbas_pts):,}',
          fontsize=18)
plt.grid(True)
plt.savefig('velocity_ps/goldstein/sbas_vs_ps_scatter.png',
            dpi=300, bbox_inches='tight')
```

The 4-layer scatter (silver / blue / green / yellow with progressive
alpha + size) is Pechnikov's pattern for showing point density without
a hexbin: high-density regions of (SBAS, PS) space appear bright
yellow, low-density regions stay grey-blue. Effective for a stack
with ~10⁵–10⁶ common pixels.

## 18.3 Authoritative parameters

```yaml
comparison:
  scatter_xy_range:        [-20, 20]      # mm/yr; clips both axes
  min_correlation:         0.7            # Pearson r acceptance gate
  resample_method:         "nearest"      # PS → SBAS grid; preserves sparsity
  geocoding:               "auto"         # try ra2ll, fall back to scipy.griddata
```

## 18.4 Output schema

### `velocity_ps/goldstein/comparison_stats.json`

```json
{
  "n_common_pixels":       42813,
  "pearson_r":             0.78,
  "pearson_p":             1.4e-5,
  "mean_diff_mm_yr":       1.2,
  "median_diff_mm_yr":     0.4,
  "mad_diff_mm_yr":        2.1,
  "rms_diff_mm_yr":        4.8,
  "sign_agreement_pct":    87.3,
  "sbas_min_max_mm_yr":    [-50.9, 8.1],
  "ps_min_max_mm_yr":      [-49.4, 7.8],
  "velocity_at_njintout": {
    "sbas": 5.85,
    "ps":   6.12
  }
}
```

### `velocity_ps/goldstein/sbas_vs_ps_scatter.png` (fig 27)

300 dpi for print + 96 dpi web variant.

## 18.5 Acceptance gates

- **Pearson r ≥ 0.7** over all common AOI pixels with both estimates
  finite — the central scientific validation of v2.
- **Sign agreement ≥ 80 %** at common pixels.
- **PS velocity at Njintout has the same sign as SBAS** (both positive
  for the v2 Foumban result).
- `comparison_stats.json` parses cleanly and contains all keys listed
  in §18.4.
- Fig 27 exists and is non-empty.

If `pearson_r < 0.7`, investigate before proceeding to Step 19:

1. Did the geocoding fall back to scipy.griddata correctly? (Check log
   for "ra2ll failed".)
2. Is the PS grid spatially aligned with the SBAS grid? (Verify
   `interp_like` worked — `vel_ps_on_sbas` should not be all-NaN.)
3. Are the two velocity fields computed over the **same set of dates**?
   PS uses `pairs_best` (from Step 16's filter); SBAS uses the full
   145-pair stack pre-filter. If pairs diverged, agreement degrades.

## 18.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Compare in radar coordinates | Both must be **AOI-clipped in WGS84** so that PS pixels at ~14 m are aligned with SBAS pixels at ~50 m on a common grid |
| Use `linear` interpolation for PS → SBAS | PS is sparse; linear interp would smear high-quality pixels into NaN regions. **Use `nearest`** |
| Treat PS as a dense field — every pixel has a value | PS is sparse (~5–10 % of AOI) by design. After `interp_like(method='nearest')`, the PS array on the SBAS grid still has many NaN pixels (the ones outside the high-coherence mask) — this is correct |
| Skip the geocoding fallback to scipy.griddata | The v1 ra2ll bug may recur; fail gracefully to scipy.griddata |
| Compare absolute values (e.g. velocity magnitude) | The sign matters — Njintout's positive velocity is the central observation. Use signed values |
| Render the scatter as a single layer | The 4-layer alpha/size pattern is Pechnikov's; it produces a much more readable density plot than a single scatter or a hexbin |

## 18.7 Notebook conventions

`notebooks/16_sbas_vs_ps.ipynb`:

- Autoreload boilerplate.
- Cell 1: load both velocity fields + AOI; geocode + clip.
- Cell 2: interp PS onto SBAS grid, NaN-mask, compute statistics.
- Cell 3: render fig 27.
- Cell 4: print summary table — `pearson_r`, `sign_agreement_pct`,
  `velocity_at_njintout` (SBAS vs PS).

---

*Next:* [Step 19 — Geocoded export + 3D viewer](spec_step19_export.md)
