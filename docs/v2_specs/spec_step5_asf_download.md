# Spec Step 5 — ASF Download (Mode A) (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/asf_download.py` (called from `notebooks/03_asf_download.ipynb`)
**Mode:** A only — *skipped entirely* in Mode B

Downloads only the **IW2 subswath** of each non-excluded scene from
`inventory/asf_query.csv` into `inventory.asf.cache_dir`. Uses
PyGMTSAR's `ASF` helper (which wraps `asf_search.download` with
subswath-aware filtering) to fetch ~300 MB per scene instead of ~8 GB
for the full SAFE archive. Resumable via per-scene `.done` markers.

---

## 5.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `inventory/asf_query.csv` (from Step 4), `parameters.yaml::inventory.asf` |
| Outputs | SLC ZIPs in `<cache_dir>/` (one ZIP per scene, subswath-only); `inventory/asf_download.log` |
| Wall-clock | ≈ 30–60 min for 33 scenes × 300 MB on a fast residential connection |
| Memory | < 500 MB (per-scene streaming) |
| Disk required | ≈ **10 GB** in `cache_dir` for 33 × 300 MB |
| Mode | A only |

## 5.2 Algorithm

```python
import os
import pandas as pd
from pygmtsar import ASF

# 1. Load query results, drop excluded
df = pd.read_csv('inventory/asf_query.csv')
to_download = df[~df['excluded']].copy()
scene_names = to_download['sceneName'].tolist()
print(f'  scheduled : {len(scene_names)} scenes')

# 2. Initialise PyGMTSAR ASF helper from env
username = os.environ['ASF_USERNAME']
password = os.environ['ASF_PASSWORD']
asf = ASF(username, password)

# 3. Download (subswath-only)
DATADIR    = '<cache_dir>'
SUBSWATH   = 2                  # IW2 only — Foumban fits inside
asf.download(
    DATADIR,
    scene_names,
    SUBSWATH,
    n_jobs=4,                   # parallel downloads
    retries=3,
    timeout=60,
)
```

`pygmtsar.ASF.download(DATADIR, scenes, subswath)` internally:

1. Resolves each scene's full ASF download URL.
2. Streams just the manifest, the IW{subswath} annotation XML, and the
   IW{subswath} measurement TIFF from the SAFE archive into a
   filtered `.zip` in `DATADIR`.
3. Writes a per-scene `.done` marker on success; subsequent runs skip
   already-complete scenes.

The result is a directory of ZIPs that PyGMTSAR's `S1.scan_slc` can
read directly in Step 6.

## 5.3 Authoritative parameters

```yaml
inventory:
  asf:
    username:        "${ASF_USERNAME}"
    password:        "${ASF_PASSWORD}"
    cache_dir:       "D:/These/Article_Yap/results/insar_processing/slc_cache"
    n_jobs:          4
    retries:         3
    timeout_seconds: 60

bursts:
  subswath:          2          # IW2 (auto-detected after Step 7 for first run; pinned thereafter)
```

| Parameter | Value | Why |
|---|---|---|
| `n_jobs` | 4 | balance between bandwidth saturation and ASF rate limits |
| `retries` | 3 | per-file HTTP retry budget |
| `timeout_seconds` | 60 | per-request timeout |
| `subswath` | 2 | Foumban AOI fits entirely within IW2; for new AOIs run Step 7 once on a single scene first to determine the correct subswath, then pin it |

## 5.4 Resumability

The PyGMTSAR `ASF.download()` writes a `.<sceneName>.done` marker after
each successful scene. On a re-run:

- Scenes with their `.done` marker are **skipped** silently.
- Scenes whose `.zip` exists but `.done` is missing (interrupted
  download) are **re-attempted**.
- A failed download (after `retries` attempts) is logged but does not
  abort the batch; the script continues with the next scene.

This makes Step 5 fully resumable across network outages or laptop
sleep.

## 5.5 Output schema

| File | Format | Content |
|---|---|---|
| `<cache_dir>/S1A_IW_SLC__1SDV_<scene>.zip` | ZIP | filtered SAFE: only manifest + IW{subswath} annotation/measurement XMLs and TIFFs |
| `<cache_dir>/.<scene>.done` | empty marker | written after successful download |
| `inventory/asf_download.log` | log | per-scene status (scheduled / downloaded / skipped / failed) with timestamps and bytes-transferred |

Each ZIP is a *valid* Sentinel-1 SAFE archive at the SubSwath level —
PyGMTSAR's `S1.scan_slc(DATADIR, subswath=2)` recognises them as
ordinary SLCs in Step 6.

## 5.6 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Set `subswath` to all three (1, 2, 3) when only IW2 covers the AOI | Pin `subswath=2` for Foumban; the unused subswaths waste ~600 MB/scene each |
| Run Step 5 on the host's `insar-env` conda environment | `pygmtsar` is installed in the Docker container; run `MSYS_NO_PATHCONV=1 docker exec pygmtsar python /repo/scripts/asf_download.py` |
| Forget that download is sequential within a scene (the parallelism is at the SCENE level) | `n_jobs=4` parallelises across scenes; bandwidth is shared |
| Re-download all scenes after a partial failure | The `.done` marker mechanism makes Step 5 resumable; just re-run |
| Persist ASF credentials in `parameters.yaml` | Env vars only; `parameters.yaml::inventory.asf.username` reads `${ASF_USERNAME}` at YAML-load time |
| Store the cache under `output_root` if `output_root` is on a small disk | The 33 × 300 MB ≈ 10 GB cache should live on a drive with ≥ 50 GB free; Foumban v2 puts it on D: |

## 5.7 Validation gates

- After Step 5, `<cache_dir>/` contains exactly **33** `.zip` files for
  the Foumban Mode-A run.
- Each ZIP is a valid SAFE: `python -c "from pygmtsar import S1; S1.scan_slc(cache_dir, subswath=2)"` returns a 33-row DataFrame.
- Per-scene size is in [200 MB, 400 MB] (subswath-only). A scene
  exceeding 1 GB indicates the subswath filter failed and should be
  investigated.
- All 33 `.done` markers are present.
- Aggregate bytes downloaded reported in `asf_download.log` ≈ 10 GB.

## 5.8 Notebook conventions

`notebooks/03_asf_download.ipynb`:

- Second cell: confirm env vars set (`os.environ['ASF_USERNAME']`).
- Print pre-flight check: free disk space at `cache_dir`, expected
  download size (33 × 300 MB ≈ 10 GB), estimated wall-clock at the
  measured bandwidth.
- Run the download and tail the log.
- Print summary table: scheduled / downloaded / skipped / failed.

## 5.9 Mode B — short-circuit

In Mode B (`inventory.source: "local"`), Step 5 is **skipped**. The
notebook prints "Mode B detected — skipping ASF download; using local
archive at `<inventory.local.slc_input>`" and proceeds directly to
Step 6.

---

*Next:* [Step 6 — Scene-level inventory](spec_step6_data_inventory.md)
