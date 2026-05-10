# Spec Step 8 — DEM and Orbits (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/dem_orbits.py` (called from `notebooks/06_dem_orbits.ipynb`)

Downloads the Copernicus GLO-30 (1 arc-second ≈ 30 m) DEM tile that
covers the buffered AOI plus a margin, and the Sentinel-1 precise orbit
ephemerides (POEORB) for every retained scene. Both are sourced from
the public **insar.dev** mirror — no Copernicus credentials required.

---

## 8.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `aoi/aoi_buffered.geojson`, `inventory/slc_inventory.csv` (retained scenes), `parameters.yaml::dem`, `parameters.yaml::orbits` |
| Outputs | `dem/dem_cameroon_glo30.nc`, `dem/download_report.json`, `dem/dem_preview.html`, `orbits/*.EOF`, fig 3 (`dem/dem_with_frames.png`) |
| Wall-clock | ~5 min (DEM ~50 MB, 33 EOFs ~17 MB total — bandwidth-bound) |
| Memory | < 1 GB |

## 8.2 Algorithm

```python
from pygmtsar import S1, Stack
import geopandas as gpd

aoi = gpd.read_file('aoi/aoi_buffered.geojson').to_crs('EPSG:4326')

# 1. Initialise stack (lightweight — just for the DEM and orbit helpers)
scenes = S1.scan_slc(DATADIR, subswath=2)
sbas = Stack(WORKDIR, drop_if_exists=False).set_scenes(scenes).set_reference(REFERENCE)

# 2. DEM — Copernicus GLO-30 via insar.dev mirror
sbas.download_dem(
    aoi,
    product='1s',                    # GLO-30; '3s' for GLO-90
    margin=dem.margin_deg,            # 0.10° additional buffer
)
dem = sbas.get_dem()                 # xarray.DataArray, EPSG:4326, 30 m posting
dem.to_netcdf('dem/dem_cameroon_glo30.nc')

# 3. POEORB orbits — auto-detected by reference date span
sbas.download_orbits(
    n_jobs=8,
    retries=30,
    timeout=30,
    prefer_poeorb=True,               # POEORB if available, else RESORB
)
# .EOF files land in <output_root>/orbits/

# 4. Render fig 3 + Folium DEM preview
render_dem_with_frames(dem, sbas.to_dataframe(), aoi,
                       'dem/dem_with_frames.png')
render_dem_folium_preview(dem, aoi, 'dem/dem_preview.html')
```

## 8.3 Authoritative parameters

```yaml
dem:
  provider:    "GLO"          # Copernicus GLO-30 (per spec); "SRTM" also supported
  product:     "1s"           # 30 m  (use "3s" for 90 m GLO-90)
  margin_deg:  0.10           # ~11 km — additional buffer beyond aoi_buffered

orbits:
  n_jobs:           8         # parallel download workers (PyGMTSAR default)
  retries:          30        # per-file HTTP retry budget
  timeout_seconds:  30        # request timeout
  prefer_poeorb:    true      # POEORB (~21 d after acquisition, ±5 cm)
                              # else fall back to RESORB (~3 h after, ±5 m)
```

| Parameter | Value | Why |
|---|---|---|
| `dem.provider` | GLO | Copernicus GLO-30 is **noticeably better than SRTM** over Cameroon (vegetation gaps in SRTM) |
| `dem.product` | 1s | 30 m horizontal posting; matches the radar grid resolution after geocoding (Step 9 with `coarsen=12` → ~360 m, well above DEM resolution) |
| `dem.margin_deg` | 0.10 | ≈ 11 km safety margin beyond the 0.02° buffered AOI; ensures full DEM coverage after reprojection / geocoding |
| `orbits.prefer_poeorb` | true | POEORB precision (±5 cm) far exceeds RESORB (±5 m); for v2 Foumban all 33 scenes are > 21 d old so all should be POEORB |

## 8.4 Output schema

| File | Format | Content |
|---|---|---|
| `dem/dem_cameroon_glo30.nc` | NetCDF (h5netcdf) | xarray DataArray with dims `(lat, lon)`, EPSG:4326, vertical: ellipsoidal heights (Copernicus GLO-30 ships EGM2008 → PyGMTSAR converts to ellipsoidal via EGM96 grid) |
| `dem/download_report.json` | JSON | `{"provider": "GLO", "product": "1s", "extent_lonlat": [...], "n_tiles": ..., "size_mb": ..., "vertical_datum": "ellipsoidal"}` |
| `dem/dem_preview.html` | Folium HTML | DEM raster overlay (terrain colormap), AOI boundary, basemap toggle |
| `dem/dem_with_frames.png` | PNG (fig 3, 300 dpi) | Pechnikov cell 45 equivalent — DEM grayscale + scene footprints (orange) + AOI (red) |
| `orbits/S1A_OPER_AUX_POEORB_*.EOF` | XML | one POEORB per scene |

## 8.5 fig 3 — DEM with frames (Pechnikov cell 45)

```python
plt.figure(figsize=(12, 4), dpi=300)
dem[::4, ::4].plot.imshow(cmap='gray')         # decimate for speed
sbas.to_dataframe().plot(color='orange', alpha=0.01, ax=plt.gca())
aoi.boundary.plot(ax=plt.gca(), color='red', alpha=1)
plt.title('Sentinel-1 Frame on DEM', fontsize=18)
plt.savefig('dem/dem_with_frames.png', dpi=300, bbox_inches='tight')
```

## 8.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use SRTM-1 instead of Copernicus GLO-30 over Cameroon | SRTM has more vegetation-filled gaps in tropical canopies; GLO-30 is the v2 default |
| Forget the EGM2008 → ellipsoidal conversion | PyGMTSAR's `download_dem` handles this internally via the EGM96 grid; verify the output has `vertical_datum == "ellipsoidal"` in the metadata |
| Skip the `margin_deg` (use only the buffered AOI as DEM extent) | The radar grid's reprojection to geographic coords expands beyond the buffered AOI; without margin, the DEM would have NaN holes at the edges |
| Provide Copernicus DataSpace credentials | PyGMTSAR uses the public **insar.dev** mirror for both DEM and orbits — no auth needed |
| Use RESORB orbits when POEORB are available | RESORB has 100× worse precision; v2 mandates `prefer_poeorb: true` |
| Hardcode `provider: SRTM` for testing | The full v2 pipeline requires GLO-30; testing with SRTM produces different velocity fields and breaks acceptance gates |

## 8.7 Validation gates

- `dem/dem_cameroon_glo30.nc` opens with `xarray.open_dataset` and has
  shape ≈ 1100 × 1100 cells (for the buffered Foumban AOI + 0.10° margin).
- `dem/download_report.json` reports `n_tiles ≥ 1`, `size_mb ≈ 50`,
  `vertical_datum == "ellipsoidal"`.
- `orbits/` contains **33** POEORB EOF files (one per retained scene),
  none of them RESORB. If any are RESORB, the script logs a warning
  and lists the affected dates.
- `dem/dem_with_frames.png` exists and is non-empty.
- DEM elevation range: **1100 m – 1500 m** (Foumban plateau).
- DEM has < 1 % NaN pixels in the buffered AOI region.

## 8.8 Notebook conventions

`notebooks/06_dem_orbits.ipynb`:

- Autoreload boilerplate.
- Print summary: DEM extent, size, NaN fraction, elevation min/max;
  orbit type histogram (POEORB / RESORB).
- Display fig 3 inline.

---

*Next:* [Step 9 — Stack preprocessing (reframe + align + geocode)](spec_step9_preprocessing.md)
