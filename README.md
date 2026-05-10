# Insar_Timeserie_v2

Second-iteration SBAS-InSAR pipeline for monitoring slow ground-deformation
on the Cameroon Volcanic Line.

**Author:** NEGOU Jospen — PhD Engineering Research, geomatics
**Status:** scaffolding — implementation begins from clean v2 specifications

---

## Scientific target

Detect precursor surface deformation of the **catastrophic landslide of
2025-09-19 at Njintout / Fepouoche** (Foumban arrondissement, Ouest region,
Cameroon — ~100 houses destroyed) using 16 months of Sentinel-1 IW SLC
acquisitions (June 2024 → October 2025) on ascending track 59.

GPS of failure point: **5.7330240949796805 °N, 10.889707881643059 °E**.

## Why a v2

This repository is the second-iteration implementation of the pipeline
originally developed in
[`insar-subsidence-monitoring`](https://github.com/NEGOUJospen/insar-subsidence-monitoring).
The v1 pass produced the headline result reproducibly (LOS velocity
**+5.85 mm yr⁻¹** at the failure point, R² = 0.35, +8.57 mm cumulative
LOS displacement over 16 months) but accumulated significant technical
debt during the discovery phase: upstream-library bugs, platform-specific
quirks, and parameter values empirically tuned to the tropical AOI.

v2 is a **clean re-implementation against post-mortem specifications**
that bake in every workaround, parameter tuning, and platform constraint
discovered during v1. The goal is a deterministic, fully reproducible
pipeline that another researcher can re-run end-to-end without
re-deriving the parameter choices.

## Methodological framework

| Pass | Filter | Status |
|---|---|---|
| **A — baseline** | Goldstein adaptive (Chi 2021) | implemented in v2 |
| **B — innovation** | Restormer Transformer (Zamir 2022) | deferred (~261 h CPU) |

## Roadmap

- [ ] Step 1 — Project overview
- [ ] Step 2 — Data inventory & directory structure
- [ ] Step 3 — AOI selection (Foumban arrondissement)
- [ ] Step 4 — Data inventory (executable)
- [ ] Step 5 — Burst selection
- [ ] Step 6 — DEM and orbits
- [ ] Step 7 — Preprocessing (TOPS ESD coregistration)
- [ ] Step 8 — SBAS pair network
- [ ] Step 9 — Interferograms (with manual PSF bypass)
- [ ] Step 10 — Goldstein filter
- [ ] Step 11 — Restormer filter (deferred)
- [ ] Step 12 — SNAPHU unwrapping (γ ≥ 0.080)
- [ ] Step 13 — SBAS least-squares inversion
- [ ] Step 14 — Velocity (linear + STL)
- [ ] Step 15 — Geocoded export (GeoTIFF / GeoJSON / Folium)
- [ ] Step 16 — Validation
- [ ] Step 17 — Orchestration

## License

To be determined.
