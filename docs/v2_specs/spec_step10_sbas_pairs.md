# Spec Step 10 — SBAS Pair Network (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/sbas_pairs.py` (called from `notebooks/08_sbas_pairs.ipynb`)

Generates the small-baseline subset of interferometric pairs from the
33-scene preprocessed stack: every (reference, secondary) date pair
within the temporal-baseline and perpendicular-baseline thresholds, then
applies a connectivity filter that drops dates participating in fewer
than `min_pairs_per_date` pairs. Renders the baseline graph (fig 5).

---

## 10.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | preprocessed stack at `stack/raw_stack/` (Step 9), `parameters.yaml::sbas` |
| Outputs | `interferograms/pairs_list.csv`, `interferograms/pairs_summary.json`, `interferograms/baseline_graph.png` (fig 5) |
| Wall-clock | ~30 s |
| Memory | < 500 MB |

## 10.2 Algorithm

```python
from pygmtsar import Stack

sbas = Stack(WORKDIR).set_reference(REFERENCE)

# 1. Generate all pairs within (Δt, B⊥) thresholds
baseline_pairs = sbas.sbas_pairs(
    days=sbas_cfg.max_temporal_baseline_days,        # 60
    meters=sbas_cfg.max_perpendicular_baseline_m,    # 150
)

# 2. Connectivity filter — drop dates with fewer than min_pairs_per_date
baseline_pairs = sbas.sbas_pairs_limit(
    baseline_pairs,
    limit=sbas_cfg.min_pairs_per_date,               # 2
    iterations=sbas_cfg.connectivity_filter_iterations,  # 3
)

# 3. (Optional) drop pairs touching specific dates
#    The 5 Foumban exclusions were already applied in Step 6 (inventory),
#    so this list is empty for v2 unless a new outlier emerges
if sbas_cfg.exclude_pair_dates:
    baseline_pairs = sbas.sbas_pairs_filter_dates(
        baseline_pairs,
        sbas_cfg.exclude_pair_dates,
    )

# 4. Persist
baseline_pairs.to_csv('interferograms/pairs_list.csv', index=False)
write_pairs_summary(baseline_pairs, 'interferograms/pairs_summary.json')

# 5. Baseline graph (fig 5 — Pechnikov cell 57)
render_baseline_graph(baseline_pairs, sbas.reference,
                      'interferograms/baseline_graph.png')
```

`Stack.sbas_pairs(days, meters)` enumerates all date pairs (i, j) such
that `|date_j - date_i| ≤ days` AND `|B_perp_j - B_perp_i| ≤ meters`.
The reference date is treated like any other date in the network — its
purpose is to anchor the perpendicular-baseline reference frame, not
to force pair inclusion.

`sbas_pairs_limit` iteratively prunes dates with fewer than `limit`
remaining pairs. Three iterations are usually enough; a fourth
iteration after iteration 3 is a no-op for v2 Foumban.

## 10.3 Authoritative parameters

```yaml
sbas:
  max_temporal_baseline_days:      60        # ≈ 5 cycles of S1A 12-d repeat
  max_perpendicular_baseline_m:    150       # PyGMTSAR default
  min_pairs_per_date:              2         # connectivity floor
  connectivity_filter_iterations:  3
  exclude_pair_dates:              []        # filled only if a new outlier appears
```

| Parameter | Value | Why |
|---|---|---|
| `max_temporal_baseline_days` | 60 | tropical decorrelation is faster than alpine; Pechnikov used 300 d for Gastein but Cameroon vegetation forces a tighter window |
| `max_perpendicular_baseline_m` | 150 | well below the ~5 km critical baseline at 30 m DEM resolution → topographic-phase sensitivity stays low |
| `min_pairs_per_date` | 2 | every date must connect to ≥ 2 others; isolated dates would have rank-deficient lstsq inversion in Step 15 |
| `connectivity_filter_iterations` | 3 | empirically converges in ≤ 3 iterations on the Foumban stack |

## 10.4 Output schema

### `interferograms/pairs_list.csv`

Columns:

```
ref, rep, days, ref_baseline, rep_baseline, b_perp, pair
```

| Column | Type | Notes |
|---|---|---|
| `ref` | YYYY-MM-DD | reference (earlier) date |
| `rep` | YYYY-MM-DD | repeat (later) date |
| `days` | int | temporal baseline `rep - ref` |
| `ref_baseline`, `rep_baseline` | float (m) | perpendicular baseline of each date relative to the master |
| `b_perp` | float (m) | `rep_baseline - ref_baseline` |
| `pair` | str | `<ref>_<rep>` formatted ID (used as xarray coordinate downstream) |

### `interferograms/pairs_summary.json`

```json
{
  "n_dates":            33,
  "n_pairs":            145,
  "max_days":           60,
  "max_b_perp":         150,
  "min_pairs_per_date": 2,
  "connectivity_iterations": 3,
  "reference_date":     "2025-02-25",
  "date_range":         ["2024-06-30", "2025-10-23"],
  "b_perp_min_max":     [-148, 142],
  "days_min_max":       [12, 60],
  "exclude_pair_dates": []
}
```

## 10.5 Expected v2 result (Foumban)

| Metric | Expected |
|---|---|
| Input dates | 33 |
| Pairs after `sbas_pairs(days=60, meters=150)` | ~150 |
| Pairs after `sbas_pairs_limit(limit=2, iterations=3)` | **145** |
| Dates retained | 33 (none lost — all participate in ≥ 2 pairs) |

## 10.6 Baseline graph (fig 5 — Pechnikov cell 57)

```python
plt.figure(figsize=(12, 4), dpi=300)

# All unique dates with their baseline
df = pd.DataFrame(np.concatenate([
    baseline_pairs[['ref', 'ref_baseline']],
    baseline_pairs[['rep', 'rep_baseline']],
]), columns=['date', 'baseline']).drop_duplicates()
sns.scatterplot(x='date', y='baseline', data=df, marker='o', color='b', s=40)
# Reference in red on top
sns.scatterplot(x='date', y='baseline',
                data=df[df.date==sbas.reference],
                marker='o', color='r', s=40, zorder=1000)
# Pair connections
for _, row in baseline_pairs.iterrows():
    plt.plot([row.ref, row.rep], [row.ref_baseline, row.rep_baseline],
             c='#30a2da', lw=0.5)
# Date labels with adjustText
texts = [plt.text(d, b, str(d.date()), fontsize=10,
                  c='r' if str(d.date()) == sbas.reference else 'black')
         for d, b in df.values]
adjustText.adjust_text(texts)
plt.xlabel('Timeline'); plt.ylabel('Perpendicular Baseline, [m]')
plt.title('SBAS Baseline')
plt.savefig('interferograms/baseline_graph.png', dpi=300, bbox_inches='tight')
```

300 dpi for print + 96 dpi web variant.

## 10.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use Pechnikov's `days=300, meters=200` for Foumban | Tropical AOIs decorrelate faster; v2 mandates `days=60, meters=150` |
| Trust `Stack.baseline_table()` if it raises `TypeError` | This is the v1 PyGMTSAR upstream bug. **For v2: try without the patch first**; if `TypeError` recurs, apply the v1 class-level monkey patch from `scripts/preprocessing.py` |
| Set `min_pairs_per_date = 1` | A date with only 1 pair contributes a rank-deficient row to the lstsq matrix; Step 15 inversion may produce nonsense at that date |
| Re-run with a different reference date and expect downstream caches to be valid | Reference date determines the perpendicular-baseline frame; changing it invalidates all downstream caches |
| Forget that v1's `2025-04-20` (S1C) and `2025-10-11` (B⊥ outlier) are excluded at Step 6 | These are inventory-level exclusions, not pair-level. Step 10's `exclude_pair_dates` is reserved for emergent outliers discovered LATER (e.g. by Step 15 quality scan); leave empty for the first run |

## 10.8 Validation gates

- `interferograms/pairs_list.csv` parses cleanly.
- Number of pairs is **145 ± 2**.
- All retained dates participate in ≥ 2 pairs (verify by groupby on
  `ref` + `rep` columns).
- Maximum temporal baseline ≤ 60 d.
- Maximum |B⊥| ≤ 150 m.
- `interferograms/baseline_graph.png` exists and is non-empty.

## 10.9 Notebook conventions

`notebooks/08_sbas_pairs.ipynb`:

- Autoreload boilerplate.
- Print `pairs_summary.json` inline.
- Display fig 5 inline.
- Optional: `df.groupby('ref').size().describe()` to inspect
  per-date pair count distribution.

---

*Next:* [Step 11 — Persistent-Scatterer Function (PSF)](spec_step11_psf.md)
