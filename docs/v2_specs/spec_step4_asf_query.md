# Spec Step 4 — ASF Query (Mode A) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/asf_query.py` (called from `notebooks/02_asf_query.ipynb`)
**Mode:** A only — *skipped entirely* in Mode B (local archive)

Queries the Alaska Satellite Facility (ASF) Vertex catalogue for
Sentinel-1A IW SLC products that intersect the buffered AOI within the
configured date window, polarisation, and orbit constraints. Persists
the resulting scene list as `inventory/asf_query.csv` for Step 5
(download) to consume.

---

## 4.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `aoi/aoi_buffered.geojson`, `config/parameters.yaml::dates`, `parameters.yaml::sentinel1`, `parameters.yaml::inventory.asf` (credentials in env vars) |
| Outputs | `inventory/asf_query.csv` (one row per matching scene) |
| Wall-clock | ~10–30 s for a 16-month window over Foumban (network-bound) |
| Memory | < 200 MB |
| Mode | A only |

## 4.2 Algorithm

```python
import asf_search as asf
import geopandas as gpd

# 1. Load buffered AOI as WKT
aoi = gpd.read_file('aoi/aoi_buffered.geojson').to_crs('EPSG:4326')
wkt = aoi.geometry.iloc[0].wkt

# 2. Issue ASF Vertex query
results = asf.geo_search(
    intersectsWith=wkt,
    platform=asf.PLATFORM.SENTINEL1A,
    processingLevel=asf.PRODUCT_TYPE.SLC,
    beamMode=asf.BEAMMODE.IW,
    polarization=asf.POLARIZATION.VV_VH,           # dual-pol acquisitions
    flightDirection=asf.FLIGHT_DIRECTION.ASCENDING,
    relativeOrbit=59,                              # explicit pin (or auto-detect — see 4.4)
    start='2024-06-02',
    end='2025-10-30',
)

# 3. Convert to DataFrame and persist
df = pd.DataFrame([{
    'sceneName':              r.properties['sceneName'],
    'startTime':              r.properties['startTime'],
    'stopTime':               r.properties['stopTime'],
    'relativeOrbit':          r.properties['relativeOrbit'],
    'absoluteOrbit':          r.properties['absoluteOrbit'],
    'perpendicularBaseline':  r.properties.get('perpendicularBaseline'),
    'temporalBaseline':       r.properties.get('temporalBaseline'),
    'flightDirection':        r.properties['flightDirection'],
    'polarization':           r.properties['polarization'],
    'centerLat':              r.properties['centerLat'],
    'centerLon':              r.properties['centerLon'],
    'granuleType':            r.properties['granuleType'],
    'sceneSize':              r.properties.get('bytes'),
    'url':                    r.properties['url'],
    'wkt':                    str(r.geometry),
} for r in results])
df = df.sort_values('startTime').reset_index(drop=True)
df.to_csv('inventory/asf_query.csv', index=False)
```

The ASF query uses bbox-intersect. Filtering for *exact* polygon
intersect is unnecessary because the buffered AOI already over-covers
the actual AOI by 0.02° (~2 km).

## 4.3 Authoritative parameters

```yaml
inventory:
  source: "asf"

  asf:
    username:      "${ASF_USERNAME}"             # NASA Earthdata Login
    password:      "${ASF_PASSWORD}"             # via env or .env (gitignored)
    cache_dir:     "D:/These/Article_Yap/results/insar_processing/slc_cache"
    n_jobs:        4
    retries:       3
    timeout_seconds: 60

  exclude_dates:
    - "2025-04-02"
    - "2025-04-14"
    - "2025-04-20"
    - "2025-04-26"
    - "2025-10-11"
  exclude_scene_ids: []

sentinel1:
  polarization:     "VV"
  orbit_direction:  "ASCENDING"
  relative_orbit:   59          # set to null to auto-detect (see 4.4)

dates:
  start: "2024-06-02"
  end:   "2025-10-30"
```

Credentials live in env vars (`$env:ASF_USERNAME`, `$env:ASF_PASSWORD`)
or a gitignored `.env` file — **never** committed. The Earthdata
account is free at <https://urs.earthdata.nasa.gov/users/new>.

## 4.4 Auto-detection of `relative_orbit` (when set to null)

When `sentinel1.relative_orbit` is not pinned, the script:

1. Issues the same `asf.geo_search` without the `relativeOrbit` filter.
2. Groups results by `relativeOrbit`.
3. Picks the orbit with the **highest scene count** that has at least
   25 scenes over the 16-month window (i.e. one acquisition every ≤12 d).
4. Re-issues the query with the chosen `relativeOrbit` pinned, and
   persists the chosen value back to `parameters.yaml` for downstream
   steps to use.

For the Foumban AOI the dominant orbit is **59** (already the v2 default),
so this auto-detection should be a no-op.

## 4.5 Filter logic — applied AFTER the ASF query

ASF returns every scene matching the geo+date+orbit+polarisation filter.
Two further filters then run client-side:

1. **Date-window** — drop any scene whose `startTime.date()` lies outside
   `[dates.start, dates.end]`. (ASF is usually exact but defensive.)
2. **Manual exclusions** — drop any scene whose `startTime.date()` is in
   `inventory.exclude_dates` OR whose `sceneName` is in
   `inventory.exclude_scene_ids`.

The 5 Foumban-specific exclusions (truncated SAFEs + S1C cross-mission +
B⊥ outlier) are forensic findings from v1 — see §2.4 of Step 2 spec for
the rationale.

## 4.6 Output schema — `inventory/asf_query.csv`

Columns (in order):

```
sceneName, startTime, stopTime, relativeOrbit, absoluteOrbit,
perpendicularBaseline, temporalBaseline, flightDirection, polarization,
centerLat, centerLon, granuleType, sceneSize, url, wkt, excluded, exclusion_reason
```

| Column | Type | Notes |
|---|---|---|
| `sceneName` | str | Full Sentinel-1 scene ID (`S1A_IW_SLC__1SDV_…`) |
| `startTime`, `stopTime` | ISO8601 | UTC |
| `relativeOrbit` | int | 59 for Foumban |
| `absoluteOrbit` | int | unique per acquisition |
| `perpendicularBaseline` | float | metres, relative to a reference |
| `temporalBaseline` | int | days, relative to ASF's chosen reference (informational) |
| `flightDirection` | str | `ASCENDING` (filtered) |
| `polarization` | str | `VV+VH` |
| `centerLat`, `centerLon` | float | scene centre |
| `granuleType` | str | `SENTINEL_1A_FRAME` |
| `sceneSize` | int | bytes (full SAFE size; we only download subswath) |
| `url` | str | ASF download URL |
| `wkt` | str | scene footprint as WKT |
| `excluded` | bool | `True` if excluded by §4.5 filter |
| `exclusion_reason` | str | `date-window`, `exclude_dates`, `exclude_scene_ids`, or empty |

## 4.7 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Hardcode credentials in the YAML or in code | Use env vars `ASF_USERNAME` / `ASF_PASSWORD` or a gitignored `.env` file (`.gitignore` already excludes `.env`) |
| Filter polygon-intersect server-side | ASF only supports bbox-intersect; filter polygon-intersect client-side after the query if needed (for the buffered AOI it's not necessary) |
| Skip the `excluded` column | Persist the excluded scenes too (with reason) so the audit trail is complete; Step 5 download skips them |
| Use `polarization='VV'` | The actual S1 product is dual-pol VV+VH; query with `asf.POLARIZATION.VV_VH` and only download the VV subswath in Step 5 |
| Trust ASF's `temporalBaseline` for our SBAS network | ASF's value is relative to its own chosen reference, not our `2025-02-25`; recompute in Step 10 |
| Run the query inside the Docker container | `asf_search` does not need GMTSAR; run on the host via the `insar-env` conda environment for faster I/O |

## 4.8 Validation gates

- ASF query returns ≥ **38** raw scenes (every 12-d acquisition over a
  16-month window with the relevant orbit).
- After client-side filtering (date window + manual exclusions),
  **33** scenes are non-excluded.
- For Foumban, every retained scene has `relativeOrbit == 59` and
  `flightDirection == "ASCENDING"`.
- No scene has `granuleType` indicating `S1B` or `S1C` (the v2 Foumban
  query is S1A-only via `platform=PLATFORM.SENTINEL1A`).
- `inventory/asf_query.csv` parses cleanly with `pd.read_csv`.

## 4.9 Notebook conventions

`notebooks/02_asf_query.ipynb`:

- First cell: `%load_ext autoreload` + `%autoreload 2`.
- Second cell: load `.env` via `python-dotenv` so credentials are in
  the kernel.
- Print summary table: total scenes from ASF, excluded count by reason,
  retained count, B⊥ histogram, gap histogram.
- Display `inventory/asf_query.csv` head/tail and the (initial) Folium
  scene-footprints map (Step 6 will produce a more polished version).

---

*Next:* [Step 5 — ASF Download (Mode A)](spec_step5_asf_download.md)

If running in Mode B (local archive), Step 5 is also skipped; proceed
directly to [Step 6 — Scene-level inventory](spec_step6_data_inventory.md).
