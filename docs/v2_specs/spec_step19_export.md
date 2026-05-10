# Spec Step 19 — Geocoded Export + 3D Viewer (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/export.py` + `scripts/export_finalize.py` + `scripts/viewer3d.py` (called from `notebooks/17_export.ipynb`)

The final spec that produces the **complete v2 deliverable**: every
file and figure listed in §11 of `PROJECT_DESCRIPTION.md`. Outputs
land under `<output_root>/results/goldstein/`. Plus the root-level
`results/export_manifest.json` with sha256 hashes.

This is also the **most output-heavy** step: 7 data products (3
GeoTIFFs + 2 GeoJSONs + 2 VTKs) + 4 v1-derived (`r_squared.tif`,
`*_mm_month.tif`, `velocity_stl.tif`, `displacement.nc`) + 4 figures
(28 viewer3d, 29 velocity full AOI, 30 Njintout zoom, 31 Njintout
time series) + 1 Folium HTML + 1 manifest = **15+ files for the
Goldstein pass alone**.

---

## 19.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `velocity/goldstein/velocity_linear.nc` + `velocity_stl.nc` (Step 16); `velocity_ps/goldstein/velocity_ps_linear.nc` + `velocity_ps_stl.nc` (Step 17); `displacement/goldstein/displacement_timeseries.nc` (Step 15); `dem/dem_cameroon_glo30.nc` (Step 8); `interferograms/psf/psfunction.nc` (Step 11); `aoi/aoi_selected.geojson` |
| Outputs | (per pass) `results/<pass>/` containing 15+ files; root `results/export_manifest.json` |
| Wall-clock | ~30–40 min for one pass (most of it is the 29-date displacement geocoding via griddata) |
| Memory | peak ~6 GiB |

## 19.2 Algorithm

### 19.2.1 Geocode every velocity / displacement field to WGS84

```python
def geocode_to_wgs84(da, target_resolution_m=50):
    """Try sbas.ra2ll first; fall back to scipy.griddata if assertion fires."""
    try:
        return sbas.as_geo(sbas.ra2ll(da))
    except AssertionError as exc:
        log.warning(f'sbas.ra2ll failed ({exc}); falling back to scipy.griddata')
        return geocode_via_scipy_griddata(da, target_resolution_m)
```

**v1 finding:** PyGMTSAR's `Stack.ra2ll` raises an assertion if the
trans grid is 1 column larger than the data grid. v2 first attempts
`ra2ll`; if it fails, falls back to v1's scipy.griddata bypass:

1. Read `trans_inv.grd` directly (variables `lt` (lat), `ll` (lon),
   not `lat`/`lon`).
2. Build (lat, lon, value) scattered point cloud from radar grid.
3. `scipy.interpolate.griddata` onto a regular WGS84 grid at
   `target_resolution_m`.
4. AOI-clip via `rioxarray.clip`.

### 19.2.2 GeoTIFF + GeoJSON + NetCDF outputs

```python
# GeoTIFFs (per pass)
sbas.as_geo(sbas.ra2ll(psfunction)).rio.to_raster(
    'results/goldstein/psfunction.tif', compress='LZW', dtype='float32')
sbas.as_geo(sbas.ra2ll(velocity_sbas)).rio.to_raster(
    'results/goldstein/velocity_goldstein.tif', compress='LZW', dtype='float32')
sbas.as_geo(sbas.ra2ll(velocity_ps)).rio.to_raster(
    'results/goldstein/velocity_ps_goldstein.tif', ...)
# Plus v1's r_squared, mm_month, stl variants

# GeoJSONs — sample at every Nth pixel above R² threshold
df = sbas.ra2ll(velocity_sbas.round()).stack(points=['lat', 'lon']).dropna(...).to_dataframe()
df = gpd.GeoDataFrame(df['velocity'].values,
                      geometry=gpd.points_from_xy(df['lon'].values, df['lat'].values),
                      columns=['velocity'])
df.to_file('results/goldstein/velocity_goldstein.json', driver='GeoJSON')

# NetCDFs — combined velocity layers + per-date displacement (29 dates AOI-clipped)
xr.merge([vel_clip, r2_clip, vel_stl_clip]).to_netcdf(
    'results/goldstein/velocity_goldstein.nc', engine='h5netcdf')
disp_clip.to_netcdf('results/goldstein/displacement_goldstein.nc',
                     engine='h5netcdf')
```

### 19.2.3 Folium HTML — interactive web map

```python
import folium

m = folium.Map(location=[POI_LAT, POI_LON], zoom_start=14, tiles=None)
folium.TileLayer('OpenStreetMap', name='OSM').add_to(m)
folium.TileLayer(
    'https://server.arcgisonline.com/ArcGIS/rest/services/'
    'World_Imagery/MapServer/tile/{z}/{y}/{x}',
    attr='Esri World Imagery', name='Satellite').add_to(m)

# AOI boundary — pass GEOMETRY-ONLY (v1 finding: Timestamp serialisation crash)
aoi_geom_only = gpd.GeoDataFrame(geometry=aoi_gdf.geometry, crs=aoi_gdf.crs)
folium.GeoJson(aoi_geom_only.__geo_interface__,
                name='AOI boundary',
                style_function=lambda f: {'color': 'red', 'weight': 2}).add_to(m)

# High-R² velocity points (subsampled to ≤ 50k features for browser)
# … add CircleMarkers coloured by velocity (turbo cmap clipped to ±vmax) …

# Njintout pin
folium.Marker(location=[POI_LAT, POI_LON],
              icon=folium.Icon(color='red', icon='exclamation-triangle', prefix='fa'),
              popup='Njintout failure (2025-09-19)').add_to(m)

folium.LayerControl().add_to(m)
m.save('results/goldstein/folium_goldstein.html')
```

### 19.2.4 VTK 3D structured grid (Pechnikov cell 131)

```python
import pyvista as pv
from pygmtsar import NCubeVTK, XYZTiles

# Download zoom-14 satellite tiles for the AOI
gmap_tiles = XYZTiles().download(velocity_sbas_ll, 14)

for name, vel_ll in {'sbas': velocity_sbas_ll, 'ps': velocity_ps_ll}.items():
    # Decimate large grid (PS especially)
    if name == 'ps':
        vel_ll = vel_ll.sel(lat=vel_ll.lat, lon=vel_ll.lon[::4])
    vel_ll = vel_ll.sel(lat=vel_ll.lat[::2], lon=vel_ll.lon)
    ds = xr.merge([
        dem.interp_like(vel_ll, method='cubic').rename('z'),
        gmap_tiles.interp_like(vel_ll, method='cubic').round().astype(np.uint8),
        vel_ll,
    ])
    vtk_grid = pv.StructuredGrid(NCubeVTK.ImageOnTopography(
        ds.rename({'lat': 'y', 'lon': 'x'})))
    vtk_grid.save(f'results/goldstein/velocity_{name}_goldstein.vtk')
```

### 19.2.5 3D viewer screenshot (fig 28)

```python
plotter = pv.Plotter(shape=(2, 1), notebook=False, off_screen=True)

for sub_idx, name in enumerate(['sbas', 'ps']):
    plotter.subplot(sub_idx, 0)
    vtk_grid = pv.read(f'results/goldstein/velocity_{name}_goldstein.vtk')
    mesh = vtk_grid.scale([1, 1, 0.00001], inplace=True)\
                    .rotate_z(135, inplace=True)
    plotter.add_mesh(mesh, scalars='colors', rgb=True, ambient=0.2)
    plotter.add_mesh(mesh, scalars='trend',  ambient=0.2,
                      cmap='turbo', clim=(-20, 20), opacity=0.5)
    plotter.show_axes()
    plotter.add_title(f'{name.upper()} LOS Velocity', font_size=24)

plotter.screenshot('results/goldstein/viewer3d.png')        # fig 28
```

### 19.2.6 Article-targeted figs 29 / 30 / 31

These are v1's Foumban/Njintout-specific figures, retained in v2:

- **fig 29** (`velocity_goldstein.png`) — full AOI velocity map with
  R²≥0.3 mask + Njintout pin + AOI boundary; 200 dpi
- **fig 30** (`njintout_zoom_goldstein.png`) — Njintout 0.04°
  half-width zoom (~9 km × 9 km) with full + R²-masked side-by-side
  panels
- **fig 31** (`njintout_timeseries_goldstein.png`) — Njintout LOS
  displacement time series with the linear fit AND **three vertical
  event markers** (mid-July 2025, mid-August 2025, **2025-09-19**
  catastrophic) — the central article figure

### 19.2.7 Manifest with sha256 hashes

```python
import hashlib

files = []
for f in sorted(Path('results').rglob('*')):
    if not f.is_file(): continue
    sha = hashlib.sha256(f.read_bytes()).hexdigest()[:16]
    files.append({
        'path': str(f.relative_to(output_root)),
        'size_kb': round(f.stat().st_size / 1024, 1),
        'sha256_short': sha,
    })

manifest = {
    'export_date':       datetime.now(timezone.utc).isoformat(timespec='seconds'),
    'aoi_total_bounds':  list(aoi_gdf.total_bounds),
    'passes':            ['goldstein'],
    'pass_reports':      {...},
    'n_files':           len(files),
    'total_size_mb':     round(sum(f['size_kb'] for f in files) / 1024, 2),
    'files':             files,
}
Path('results/export_manifest.json').write_text(
    json.dumps(manifest, indent=2, default=str))
```

### 19.2.8 Resume pattern — `scripts/export_finalize.py`

If `export.py` crashes mid-way (e.g. Folium Timestamp bug, network
hiccup downloading tiles for VTK), `export_finalize.py` reads back
the already-saved files and produces only the missing ones (Folium
HTML + 3D viewer + manifest). Saves the ~25 min displacement
geocoding from a re-run. v1 lessons learned the hard way.

## 19.3 Authoritative parameters

```yaml
export:
  geocode_resolution_m:       50            # output GeoTIFF pixel size
  geojson_sampling:           5             # every Nth pixel for vector GeoJSON
  geojson_min_r_squared:      0.3           # only export pixels above this R²
  poi_count:                  5             # Njintout + 4 high-R² POIs
  passes:                     ["goldstein"]
  njintout_lat:               5.7330240949796805
  njintout_lon:               10.889707881643059
  events:
    - {label: "September 19, 2025 (catastrophic)", date: "2025-09-19", marker: "red"}
    - {label: "August 2025 (smaller)",              date: "2025-08-15", marker: "orange"}
    - {label: "July 2025 (smaller)",                date: "2025-07-15", marker: "orange"}

  netcdf:                     true          # toggle optional NetCDF outputs
  vtk_zoom_level:             14            # XYZTiles zoom for satellite imagery

viewer3d:
  z_scale:                    0.00001       # vertical exaggeration in PyVista
  rotate_z_deg:               135           # default camera azimuth
  opacity:                    0.5           # velocity-layer transparency
  cmap_clim_mm_yr:            [-20, 20]
```

## 19.4 Output schema — exact Gastein output set + v1 additions

Every output specified in §11 of `PROJECT_DESCRIPTION.md`. Per-pass
recap (15+ files):

| Category | Files |
|---|---|
| **Pechnikov core** | `psfunction.tif`, `velocity_goldstein.tif`, `velocity_ps_goldstein.tif`, `velocity_goldstein.json`, `velocity_ps_goldstein.json`, `velocity_goldstein.vtk`, `velocity_ps_goldstein.vtk` |
| **v1 retained** | `velocity_goldstein_mm_month.tif`, `r_squared_goldstein.tif`, `velocity_stl_goldstein.tif`, `velocity_goldstein.nc`, `displacement_goldstein.nc`, `timeseries_goldstein_at_pois.csv` |
| **Webmap** | `folium_goldstein.html` |
| **Article figures** | `viewer3d.png` (fig 28), `velocity_goldstein.png` (fig 29), `njintout_zoom_goldstein.png` (fig 30), `njintout_timeseries_goldstein.png` (fig 31) |
| **Optional NetCDF** | `psfunction.nc`, `velocity_goldstein.nc` (geographic), `velocity_ps_goldstein.nc` |
| **Root-level** | `results/export_manifest.json` |

## 19.5 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Use `sbas.ra2ll` without try/except | First attempt `ra2ll`; fall back to scipy.griddata if AssertionError. The v1 path is in `scripts/export.py::geocode_via_scipy_griddata` |
| Pass full GeoDataFrame to `folium.GeoJson(...)` | The Folium Jinja `tojson` filter crashes on pandas Timestamp columns. **Pass geometry-only**: `gpd.GeoDataFrame(geometry=aoi.geometry, crs=aoi.crs).__geo_interface__` |
| Run PyVista 3D rendering inside the Docker container without Xvfb | Use `off_screen=True` mode for VTK screenshots (no display server needed); the in-notebook interactive panel needs Xvfb on the container |
| Re-run `export.py` from scratch after a Folium crash | Use `export_finalize.py` — reads back saved files, produces only missing ones; saves ~25 min of displacement geocoding |
| Forget the article event markers in fig 31 | Three markers: mid-July 2025 (orange), mid-August 2025 (orange), **2025-09-19** (red, catastrophic). Without them the article narrative is lost |
| Hash files individually with full SHA256 | Use `sha256_short = hashlib.sha256(...).hexdigest()[:16]` — 16 hex chars is enough for collision-resistance at the manifest scale |
| Use `bbox` from rasterio that crashes on `OGR type 3` | gpd silently skips this field with a warning; safe to ignore |

## 19.6 Validation gates

- All **15+ files** per pass exist in `results/<pass>/`.
- `results/export_manifest.json` exists and is valid JSON.
- Total output size for the Goldstein pass ≈ **96 MB + ~50 MB VTKs**
  ≈ 150 MB.
- Every GeoTIFF opens in QGIS without error and has correct EPSG:4326
  CRS metadata.
- Both VTK files open in ParaView and render the AOI with recognisable
  elevation surface.
- Folium HTML opens in any browser (Chrome, Firefox, Edge) without
  console errors.
- Fig 31 shows the three event markers + the linear fit ± OLS.
- Njintout GeoTIFF pixel value at (5.7330, 10.8897) ≈ +5.85 mm yr⁻¹.

## 19.7 Notebook conventions

`notebooks/17_export.ipynb`:

- Autoreload boilerplate.
- Pre-flight: free disk on D: ≥ 5 GB, dependent NetCDFs + Zarr files
  exist (Steps 11, 15, 16, 17, 18 must be `.done`).
- Cell 1: geocode all velocity layers (try ra2ll, fall back).
- Cell 2: write GeoTIFFs + GeoJSONs + NetCDFs.
- Cell 3: render figs 29, 30, 31.
- Cell 4: render Folium HTML.
- Cell 5: download XYZ tiles + write VTKs.
- Cell 6: render fig 28 (viewer3d.png — PyVista off-screen).
- Cell 7: build manifest with sha256 hashes.
- Final cell: print summary — Njintout stats, Pearson r SBAS↔PS,
  total output size, list of all files.

## 19.8 Resume mode (`scripts/export_finalize.py`)

If `export.py` aborts mid-run, `export_finalize.py` re-uses the
existing saved files and produces only what's missing:

```bash
docker exec pygmtsar python /repo/scripts/export_finalize.py
```

It checks for the existence of each expected output and recomputes
only the missing ones — typically the Folium HTML + manifest if the
crash was at stage 12 (Folium Timestamp serialisation).

---

*Next:* [Step 20 — End-to-end orchestration](spec_step20_orchestration.md)
