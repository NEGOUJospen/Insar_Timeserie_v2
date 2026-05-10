# Spec Step 7 — Burst Selection (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/burst_selection.py` (called from `notebooks/05_burst_selection.ipynb`)

For every retained scene in `slc_inventory.csv`, parses the annotation
XML to identify which subswaths intersect the *buffered* AOI and which
individual bursts intersect the *exact* AOI. Persists the (scene,
subswath, burst_index) tuples consumed by Step 9's preprocessing stack
initialisation.

---

## 7.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `inventory/slc_inventory.csv` (retained scenes only), `aoi/aoi_selected.geojson`, `aoi/aoi_buffered.geojson` |
| Outputs | `bursts/burst_selection.csv`, `bursts/burst_selection_summary.json`, `bursts/burst_selection_preview.html` |
| Wall-clock | ~3 min (33 ZIPs × 3 subswaths × XML parse) |
| Memory | < 1 GB |

## 7.2 Algorithm

```python
buffered_aoi = gpd.read_file('aoi/aoi_buffered.geojson').to_crs('EPSG:4326')
exact_aoi    = gpd.read_file('aoi/aoi_selected.geojson').to_crs('EPSG:4326')

selected_bursts = []
for row in slc_inventory.itertuples():
    if row.excluded: continue

    with zipfile.ZipFile(row.zip_path) as zf:
        for sw in ['iw1', 'iw2', 'iw3']:
            # Find s1a-{sw}-slc-vv-*.xml in annotation/  (VV only)
            xml_entries = [n for n in zf.namelist()
                           if f'annotation/s1a-{sw}-slc-vv-' in n
                           and n.endswith('.xml')]
            if not xml_entries: continue

            xml_bytes = zf.read(xml_entries[0])
            root = ET.fromstring(xml_bytes)

            # Parse swathTiming/burstList → list of bursts
            # Each burst has azimuthTime + sensingTime + first/lastValidSample
            # Plus geolocationGridPoint for footprint
            bursts = parse_burst_list(root)
            sw_footprint = unary_union([b.footprint for b in bursts])

            # Subswath-level filter: intersects buffered AOI?
            if not sw_footprint.intersects(buffered_aoi.unary_union):
                continue

            # Burst-level filter: intersects EXACT AOI (no buffer)?
            for burst_idx, burst in enumerate(bursts):
                if burst.footprint.intersects(exact_aoi.unary_union):
                    selected_bursts.append({
                        'scene_id':           row.scene_id,
                        'date':               row.date,
                        'zip_path':           row.zip_path,
                        'subswath':           sw,
                        'burst_index':        burst_idx,
                        'azimuth_time':       burst.azimuth_time,
                        'sensing_time':       burst.sensing_time,
                        'first_valid_sample': burst.first_valid_sample,
                        'last_valid_sample':  burst.last_valid_sample,
                        'footprint_wkt':      burst.footprint.wkt,
                    })

df = pd.DataFrame(selected_bursts)
df.to_csv('bursts/burst_selection.csv', index=False)

summary = build_per_scene_summary(df, exact_aoi)
Path('bursts/burst_selection_summary.json').write_text(json.dumps(summary, indent=2))

# Coverage warning
if summary['aoi_coverage_pct'] < bursts.min_coverage_pct:
    log.warning(f"  AOI coverage {summary['aoi_coverage_pct']:.1f}% < threshold")

render_burst_selection_preview(df, exact_aoi, buffered_aoi,
                                'bursts/burst_selection_preview.html')
```

## 7.3 Authoritative parameters

```yaml
bursts:
  min_coverage_pct: 95.0
  area_crs:         "EPSG:32633"   # UTM 33N for area calc

aoi:
  buffer_deg: 0.02   # subswath selection only — same value as Step 3
```

| Parameter | Value | Why |
|---|---|---|
| `min_coverage_pct` | 95.0 | warn (do not stop) if union of kept bursts covers < 95 % of AOI |
| `area_crs` | EPSG:32633 (UTM 33N) | metric CRS for `intersection_area_km2`; close-to-equator distortion negligible |

## 7.4 Output schemas

### `burst_selection.csv` columns

```
scene_id, date, zip_path, subswath, burst_index,
azimuth_time, sensing_time, first_valid_sample, last_valid_sample,
footprint_wkt
```

### `burst_selection_summary.json`

```json
{
  "n_scenes": 33,
  "n_bursts_total": 99,
  "subswaths_used": ["iw2"],
  "per_scene": [
    {"scene_id": "...", "date": "2024-06-30",
     "subswaths": ["iw2"], "n_bursts": 3, "burst_indices": [4, 5, 6]}
  ],
  "aoi_coverage_pct": 99.7,
  "warnings": []
}
```

## 7.5 Expected v2 result (Foumban)

| Metric | Expected |
|---|---|
| Subswath used | **IW2** (single subswath) |
| Bursts per scene | 3 |
| Total bursts | 33 × 3 = **99** |
| AOI coverage | ≥ 99 % |

Foumban's bounds (10.72–11.01°E, 5.57–5.87°N) fall entirely inside one
IW2 subswath strip; only IW2 intersects the buffered AOI. **This is a
key reproducibility check — if Step 7 reports IW1 or IW3 use, something
is mis-configured.**

## 7.6 Folium preview

`bursts/burst_selection_preview.html`:

- ESRI World Imagery + OSM toggle.
- All 3 subswaths drawn as grey outlines (entire stack — informational).
- Kept bursts coloured by date (viridis).
- AOI red fill, buffered AOI orange dashed.
- Layer control toggling individual scenes.
- Tooltip: scene_id, date, subswath, burst_index.

## 7.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Mix VV and VH XML files | Filter to `*-slc-vv-*.xml` only — VH is loaded only as a coincidental check |
| Use the buffered AOI for burst selection | Buffer is for **subswath** selection only; bursts use the **exact** AOI to avoid superfluous data |
| Compute area in EPSG:4326 | Use EPSG:32633 (UTM 33N) — degree-area on a sphere is meaningless at this latitude |
| Trust `geolocationGridPoint` order | Sort by `line` then `sample` before computing the footprint polygon |
| Forget the truncated-SAFE protection | Even though 4 dates are excluded in Step 6, defensively check `total_slices ∈ {13, 14, 15}` and skip if not |
| Persist absolute paths in `zip_path` | The CSV must be portable — the `zip_path` column stores the path *relative to* `output_root` (or to the Mode-A `cache_dir`); resolve at load time |

## 7.8 Validation gates

- For each retained scene, **at least one subswath** intersects the
  buffered AOI (else error).
- Total burst count = `n_scenes × bursts_per_scene` (uniform across
  dates).
- AOI coverage ≥ 95 % (warn if 95–98, ok if ≥ 98).
- For Foumban v2: subswath = **IW2 only**, bursts/scene = **3**, total
  = **99**.
- `bursts/burst_selection.csv` parses cleanly with `pd.read_csv`.

## 7.9 Notebook conventions

`notebooks/05_burst_selection.ipynb`:

- Autoreload boilerplate.
- Final cell prints: subswaths used, total bursts, coverage %, list of
  any warnings.
- Display Folium preview inline.

---

*Next:* [Step 8 — DEM and orbits](spec_step8_dem_orbits.md)
