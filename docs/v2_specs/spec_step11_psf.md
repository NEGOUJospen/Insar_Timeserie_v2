# Spec Step 11 — Persistent-Scatterer Function (PSF) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/psf.py` (called from `notebooks/09_psf.ipynb`)

Computes the per-pixel **Persistent-Scatterer Function** (PSF) over the
33-scene stack: a normalised amplitude-stability score that downstream
multi-look operations use as a per-pixel weight (Step 12) and that the
PS analysis uses as a coherence-mask backbone (Step 17). Renders fig 4
(PS Function map).

This step **must validate the spatial coverage of the PSF map**: in v1
the PyGMTSAR `Stack.compute_ps()` produced an all-NaN PSF (silent bug
that broke every downstream interferogram). v2 first tries the
upstream `compute_ps`; if the PSF spatial coverage is < 50 %, it falls
back to the manual `compute_psf_manual.py` workaround.

---

## 11.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | preprocessed stack (Step 9), `interferograms/pairs_list.csv` (Step 10) |
| Outputs | `interferograms/psf/ps.grd` (raw average + deviation), `interferograms/psf/psfunction.nc` (PSF score), `interferograms/psf/psfunction.png` (fig 4) |
| Wall-clock | ~10–20 min for 33 dates at multilooked grid |
| Memory | peak ~6 GiB (Dask 4 workers × 1.5 GiB) |
| Disk | `psf/ps.grd` ~150 MB, `psfunction.nc` ~50 MB |

## 11.2 Algorithm

```python
import numpy as np
import xarray as xr
from pygmtsar import Stack

sbas = Stack(WORKDIR).set_reference(REFERENCE)
baseline_pairs = pd.read_csv('interferograms/pairs_list.csv')

# 1. Resolve unique dates participating in pairs
pairs, dates = sbas.get_pairs(baseline_pairs, dates=True)

# 2. PRIMARY ATTEMPT — upstream PyGMTSAR
sbas.compute_ps(dates)
ps = sbas.get_ps()                # xarray.Dataset with vars 'average', 'deviation'

# 3. VALIDATE — count finite pixels in 'average'
finite_pct = float(np.isfinite(ps.average).mean()) * 100.0
print(f'  PSF average finite coverage: {finite_pct:.1f}%')

if finite_pct < 50.0:
    # FALLBACK — v1's manual workaround
    print('  WARNING: upstream compute_ps coverage < 50% — falling back to manual')
    from scripts.compute_psf_manual import compute_psf_manual
    ps = compute_psf_manual(sbas, dates,
                             n_workers=4,
                             memory_limit='2.5GiB')

# 4. Compute PSF score
psfunction = (ps.average / (2 * ps.deviation)).rename('psf')

# 5. Persist
ps.to_netcdf('interferograms/psf/ps.grd', engine='h5netcdf')
psfunction.to_netcdf('interferograms/psf/psfunction.nc', engine='h5netcdf')

# 6. Render fig 4 (Pechnikov cell 62)
plt.figure(figsize=(12, 4), dpi=300)
psfunction.plot.imshow(cmap='gray', vmin=0.2, vmax=0.7)
plt.title('PS Function')
plt.savefig('interferograms/psf/psfunction.png', dpi=300, bbox_inches='tight')
```

The PSF formula `average / (2 × deviation)` is Pechnikov's: high values
(> 0.7) indicate stable scatterers (rocks, buildings, exposed bedrock);
low values (< 0.3) indicate decorrelated terrain (vegetation, water).

## 11.3 Authoritative parameters

```yaml
psf:
  primary_method:        "pygmtsar"   # try Stack.compute_ps first
  fallback_method:       "manual"     # if primary coverage < threshold
  fallback_threshold_pct: 50.0        # below this, fall back

  # Manual fallback — v1's compute_psf_manual.py config
  manual:
    n_workers:           4
    memory_limit:        "2.5GiB"
    chunks:              {y: 512, x: 512}
```

## 11.4 The fallback workaround (v1 finding)

In v1, `Stack.compute_ps()` returned an `xarray.Dataset` whose
`average` and `deviation` arrays were all-NaN over the spatial extent.
Every downstream `phasediff` call therefore produced all-NaN
interferograms. The bug was **silent** — no exception, no warning.
v1 lost ~2 days to debugging before discovering it.

The workaround is `scripts/compute_psf_manual.py`, which:

1. Calls `sbas.open_data(dates)` to load the SLC stack lazily.
2. Computes amplitude `np.abs(data)` per date.
3. Reduces along the date axis with `mean` and `std`, configured for
   4 Dask workers × 2.5 GiB to fit on the 13.65 GiB ceiling.
4. Saves the result in the same NetCDF schema as `Stack.get_ps()` so
   downstream code is interchangeable.

For v2: if upstream PyGMTSAR has been fixed since 2026-05, the
fallback never triggers and the manual script is dead code. The v2
mandate is to **detect the bug, not avoid it preemptively** — measuring
finite coverage at runtime is more robust than assuming the bug status.

## 11.5 Output schema

| File | Format | Content |
|---|---|---|
| `interferograms/psf/ps.grd` | NetCDF | xarray.Dataset with vars `average`, `deviation`, dims `(y, x)` |
| `interferograms/psf/psfunction.nc` | NetCDF | xarray.DataArray named `psf`, dims `(y, x)` |
| `interferograms/psf/psfunction.png` | PNG | fig 4 — gray colormap, vmin=0.2, vmax=0.7 |
| `interferograms/psf/method_used.txt` | text | `"pygmtsar"` or `"manual"` (audit trail) |
| `interferograms/psf/coverage_report.json` | JSON | `{"finite_pct": ..., "method": ..., "wallclock_sec": ...}` |

## 11.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Trust the PSF without validating spatial coverage | Always check `np.isfinite(ps.average).mean()`; fall back to manual workaround if < 50 % |
| Use the upstream `compute_ps` result silently (no logging) | Log the chosen method to `psf/method_used.txt` so the audit trail records which path ran |
| Use `n_workers=8` in the manual fallback | The manual workaround is RAM-bound (each worker holds a full date's amplitude in memory). 4 workers × 2.5 GiB = 10 GiB peak; 8 workers would OOM the 13.65 GiB ceiling |
| Skip Step 11 and pass `weight=None` to multilooking in Step 12 | Step 12 mandates PSF-weighted multilook; without PSF the result reverts to v1 behaviour and loses the sharpness improvement at built-up pixels |
| Compute PSF on the *full* stack including excluded dates | Use only `dates` from `sbas.get_pairs(baseline_pairs, dates=True)` — the 33 retained dates that actually participate in pairs |

## 11.7 Validation gates

- `interferograms/psf/psfunction.nc` opens with `xarray.open_dataset`
  and has shape matching the multilooked grid.
- PSF spatial coverage (finite pixels / total) ≥ **50 %** after either
  primary or fallback method.
- PSF mean ≥ **0.3** over finite pixels (the AOI has enough stable
  scatterers to push the mean above the noise floor).
- `interferograms/psf/method_used.txt` records `"pygmtsar"` or
  `"manual"`.
- `interferograms/psf/psfunction.png` (fig 4) exists and is non-empty.

## 11.8 Notebook conventions

`notebooks/09_psf.ipynb`:

- Autoreload boilerplate.
- Print finite coverage % BEFORE deciding fallback.
- After PSF computed, print summary: min/mean/max PSF, finite %, method
  used.
- Display fig 4 inline.

---

*Next:* [Step 12 — Multi-look + Goldstein filter (Pass A)](spec_step12_goldstein.md)
