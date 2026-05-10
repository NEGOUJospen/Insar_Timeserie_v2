# Spec Step 6 — Scene-level Inventory (executable) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/data_inventory.py` (called from `notebooks/04_data_inventory.ipynb`)

Scans the SLC ZIP directory (Mode A: `inventory.asf.cache_dir`; Mode B:
`inventory.local.slc_input`), reads `manifest.safe` from each archive
**without full extraction**, applies the manual exclusion list, and
writes a canonical `slc_inventory.csv` consumed by Steps 7–9. Renders
a Folium scene-footprints preview (figure 1).

---

## 6.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | SLC ZIPs in `<DATADIR>`; `aoi/aoi_selected.geojson`; `parameters.yaml::inventory` |
| Outputs | `inventory/slc_inventory.csv`, `inventory/scene_footprints_preview.html`, fig 1 (`inventory/inventory_scene_locations.png`) |
| Wall-clock | ~20 s for 33 ZIPs |
| Memory | < 500 MB |

## 6.2 Algorithm

```python
import zipfile
import xml.etree.ElementTree as ET
from pathlib import Path
import pandas as pd
import geopandas as gpd
from shapely.geometry import Polygon

DATADIR = (cache_dir if inventory.source == "asf"
           else local.slc_input)

rows = []
for zip_path in sorted(Path(DATADIR).glob("S1*_IW_SLC__*.zip")):
    with zipfile.ZipFile(zip_path) as zf:
        # Locate manifest.safe entry
        manifest_entry = next(n for n in zf.namelist() if n.endswith("manifest.safe"))
        xml_bytes = zf.read(manifest_entry)
        tree = ET.fromstring(xml_bytes)
        ns = {"safe": "http://www.esa.int/safe/sentinel-1.0",
              "s1":   "http://www.esa.int/safe/sentinel-1.0/sentinel-1",
              "gml":  "http://www.opengis.net/gml"}
        # Extract: scene_id, mission, mode, polarization, start/stop times,
        # absolute_orbit, relative_orbit, slice_number, total_slices, footprint
        ...
        rows.append({
            "zip_path":     str(zip_path),
            "scene_id":     ...,                   # from manifest top-level
            "mission":      ...,                   # S1A / S1B / S1C
            "mode":         "IW",
            "polarization": "VV",
            "start_time":   ...,
            "stop_time":    ...,
            "date":         ...,                   # YYYY-MM-DD
            "absolute_orbit": ...,
            "relative_orbit": ...,
            "slice_number":   ...,
            "total_slices":   ...,                 # flag truncated SAFEs
            "footprint_wkt":  ...,
        })

df = pd.DataFrame(rows).sort_values("start_time")

# Apply manual exclusions
mask_excl = df["date"].isin(inventory.exclude_dates) | \
            df["scene_id"].isin(inventory.exclude_scene_ids)
df["excluded"] = mask_excl
df["exclusion_reason"] = ""
df.loc[df["date"].isin(inventory.exclude_dates),
       "exclusion_reason"] = "exclude_dates"
df.loc[df["scene_id"].isin(inventory.exclude_scene_ids),
       "exclusion_reason"] = "exclude_scene_ids"

# Sanity: max gap detection
df_kept = df[~df["excluded"]]
gaps = df_kept["start_time"].diff().dt.days
if (gaps > inventory.max_gap_days).any():
    log.warning(f"  gap > {inventory.max_gap_days} d detected")

# Write canonical inventory
df.to_csv("inventory/slc_inventory.csv", index=False)

# Folium preview (date-coloured footprints, viridis)
render_folium_inventory_preview(df_kept, AOI, "inventory/scene_footprints_preview.html")

# Matplotlib fig 1 (Pechnikov cell 36 equivalent)
render_inventory_scene_locations(df_kept, AOI, "inventory/inventory_scene_locations.png")
```

## 6.3 Authoritative parameters

```yaml
sentinel1:
  polarization:    "VV"
  orbit_direction: "ASCENDING"
  relative_orbit:  59

dates:
  start: "2024-06-02"
  end:   "2025-10-30"

inventory:
  source:                "local"     # or "asf"
  asf:
    cache_dir:           "D:/.../slc_cache"
  local:
    slc_input:           "D:/These/Article_Yap/results/SLAVES/set1"
  max_gap_days:          24            # warn if > 2 missed 12-day cycles
  preview_colormap:      "viridis"
  exclude_dates:
    - "2025-04-02"
    - "2025-04-14"
    - "2025-04-20"
    - "2025-04-26"
    - "2025-10-11"
  exclude_scene_ids: []
```

## 6.4 Output schema — `inventory/slc_inventory.csv`

Columns (in order):

```
zip_path, scene_id, mission, start_time, stop_time, date,
absolute_orbit, relative_orbit, slice_number, total_slices,
polarization, footprint_wkt, scene_corners_lonlat,
excluded, exclusion_reason
```

| Column | Type | Notes |
|---|---|---|
| `date` | YYYY-MM-DD | from `start_time` |
| `total_slices` | int | flags 7/10/13 truncated SAFEs |
| `footprint_wkt` | str | full scene polygon |
| `scene_corners_lonlat` | str | 4 corners as `lon1,lat1;...` for Folium tooltip |
| `excluded` | bool | True if filtered out |
| `exclusion_reason` | str | `exclude_dates`, `exclude_scene_ids`, or empty |

## 6.5 Expected v2 inventory result

| Step | Count |
|---|---|
| ZIPs in `DATADIR` (Mode B from v1) | 37 |
| ZIPs in `cache_dir` (Mode A after Step 5) | 33 |
| After date-window filter | 37 (Mode B) / 33 (Mode A) — all in range |
| After manual exclusions | **33 unique non-excluded dates** |

In Mode B the 4 dates dropped from 37 → 33 (5 exclusions are applied
but some excluded dates have two scenes each, leaving 33).

In Mode A the ASF query already produced 33 retained scenes (Step 4
applied the exclusions client-side), so no further filtering occurs
here.

## 6.6 Folium preview & matplotlib fig 1

### Folium preview (`inventory/scene_footprints_preview.html`)

- ESRI World Imagery + OSM toggle.
- 33 footprint polygons coloured by date (viridis: oldest dark, newest
  yellow).
- AOI polygon (red, on top, opacity 0.4).
- Layer control + scale bar.
- Tooltip per footprint: scene_id, date, slice, total_slices.

### Matplotlib fig 1 (`inventory/inventory_scene_locations.png`)

Reproduces Pechnikov cell 36:

```python
plt.figure(figsize=(8, 4), dpi=150)
gdf.reset_index().plot(color=[colors[k] for k in gdf.index],
                       alpha=0.01, edgecolor='black', ax=plt.gca())
AOI.boundary.plot(ax=plt.gca(), color='red')
plt.title('Sentinel-1 Scenes Approximate Location', fontsize=12)
```

300 dpi for print + 96 dpi web variant (`inventory_scene_locations_web.png`).

## 6.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Extract every ZIP to inspect manifest | Use `zipfile.ZipFile.read("…/manifest.safe")` — no extraction needed |
| Trust `total_slices` blindly | Flag rows with `total_slices ∉ {13, 14, 15}` — those are the truncated SAFEs that break burst-index → ground mapping |
| Mix S1A and S1C in the stack | Cross-mission B⊥ is too large; reject S1C dates explicitly via `exclude_dates` |
| Skip the `inventory.exclude_dates` mechanism | The 5 excluded dates are non-derivable from data; v2 must reproduce them verbatim |
| Use file-modified time | Use `manifest.safe::startTime` from the XML |
| Drop the excluded rows from the CSV | Persist them with `excluded=True` so the audit trail is complete |
| Hardcode XML namespaces | Detect them dynamically from the manifest header (Sentinel-1 manifests vary slightly across IPF versions) |

## 6.8 Validation gates

- `slc_inventory.csv` has **37 rows** (Mode B) or **33 rows** (Mode A).
- Of those, exactly **33 rows have `excluded == False`** for the v2
  Foumban run.
- No row has `mission == "S1C"` and `excluded == False`.
- No retained row has `total_slices ∈ {7, 10}`. (`total_slices == 13`
  is acceptable for non-2025-04-26 acquisitions.)
- All retained `date` values lie in `[2024-06-02, 2025-10-30]`.
- Max gap between consecutive *retained* dates ≤ **36 d** (acceptable,
  with the April cluster excluded; the natural cadence is 12 d).
- Folium preview opens in a browser without `Object of type Timestamp
  is not JSON serialisable`.

## 6.9 Notebook conventions

`notebooks/04_data_inventory.ipynb`:

- Same autoreload boilerplate.
- Print summary table: total ZIPs, kept, excluded (with reason),
  date range, max gap.
- Display the Folium preview inline + fig 1.

---

*Next:* [Step 7 — Burst selection](spec_step7_burst_selection.md)
