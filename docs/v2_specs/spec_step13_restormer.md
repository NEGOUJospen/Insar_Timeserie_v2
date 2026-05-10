# Spec Step 13 — Restormer Filter (Pass B) — DEFERRED (v2)

**Status:** ⏸ DEFERRED for v2 — see [`docs/RESTORMER_DEFERRED.md`](../RESTORMER_DEFERRED.md)
**Script:** `scripts/restormer.py` (skeleton + config; not run on this workstation)

The Restormer Transformer filter (Zamir et al., CVPR 2022) is the
**Pass B innovation** of the dual A/B framework: a deep-learning
denoising model adapted for InSAR phase via sin/cos encoding. v2
preserves the slot, the config schema, the model weights path, and the
acceptance criteria — but **does not run Restormer on this CPU-only
workstation** because the estimated runtime (~261 h on 8 cores for the
145-pair Foumban stack) is impractical.

This spec exists so that a future GPU run (RTX 4080+ class, ~10–15 h)
can drop in without renumbering the rest of the pipeline.

---

## 13.1 Why deferred

| Constraint | Value |
|---|---|
| Workstation GPU | none |
| Estimated CPU runtime | ~261 h (10.9 days) on 8 cores |
| Estimated GPU runtime | ~10–15 h on a single RTX 4080 / A6000 |
| Stack size | 145 pairs × ~1.5 M pixels each |
| Tile-size × overlap budget | 256 × 32 → 32 tiles per pair → 4640 forward passes |

The full deferral analysis (architecture rationale, weights provenance,
HTTP/2 download workaround, ranked future re-run plan) is in
[`docs/RESTORMER_DEFERRED.md`](../RESTORMER_DEFERRED.md).

## 13.2 What v2 preserves (so a future run is drop-in)

### Config slot in `parameters.yaml`

```yaml
restormer:
  weights_path:           "models/restormer_insar.pth"   # gitignored (~105 MB)
  tile_size:              256
  tile_overlap:           32
  device:                 "auto"        # "auto" | "cpu" | "cuda" | "mps"
  batch_size:             1             # CPU: keep 1; GPU: 4–8

  # Architecture (must match weights — Zamir's gaussian_gray_denoising_blind)
  inp_channels:           1
  out_channels:           1
  dim:                    48
  num_blocks:             [4, 6, 6, 8]
  num_refinement_blocks:  4
  heads:                  [1, 2, 4, 8]
  ffn_expansion_factor:   2.66
  bias:                   false
  LayerNorm_type:         "BiasFree"
  dual_pixel_task:        false

inversion:
  passes:                 ["goldstein"]    # add "restormer" once Pass B has run
unwrapping:
  passes:                 ["goldstein"]
velocity:
  passes:                 ["goldstein"]
ps:
  passes:                 ["goldstein"]
export:
  passes:                 ["goldstein"]
```

The architecture must match the weights byte-for-byte. The values above
correspond to **Zamir's `gaussian_gray_denoising_blind` checkpoint**,
which v1 confirmed loads cleanly into PyTorch.

### Weights location

- File: `models/restormer_insar.pth`
- Size: ~105 MB
- **Gitignored** (`.gitignore` excludes `*.pth` because GitHub's hard
  100 MB per-file limit blocks the push otherwise)
- Distribution: link in `docs/RESTORMER_DEFERRED.md` to the upstream
  Zamir Drive folder; sha256 hash recorded for reproducibility.

### Repo paths

```
docs/v2_specs/spec_step13_restormer.md   ← this file
scripts/restormer.py                     ← skeleton invocation
models/restormer_insar.pth               ← gitignored
interferograms/restormer/                ← empty until Pass B runs
unwrapped/restormer/                     ← empty
displacement/restormer/                  ← empty
velocity/restormer/                      ← empty
results/restormer/                       ← empty
```

## 13.3 Algorithm (for the future GPU run)

```python
import torch
from scripts.restormer import Restormer, sin_cos_encode, sin_cos_decode

# 1. Load Pass A multi-looked PHASE (NOT Goldstein-filtered phase)
phase_complex = sbas.phasediff(pairs, data)                  # complex64
phase_complex = sbas.multilooking(phase_complex, weight=psfunction,
                                   wavelength=200, coarsen=(1, 4))

# 2. Encode complex phase as 2-channel real (sin, cos)
sin_cos = sin_cos_encode(phase_complex)                      # (pair, 2, y, x)

# 3. Initialise Restormer at the architecture matching the weights
model = Restormer(**restormer_cfg.architecture)
model.load_state_dict(torch.load(restormer_cfg.weights_path,
                                  map_location=restormer_cfg.device))
model.eval()
model.to(restormer_cfg.device)

# 4. Tile-by-tile inference (256 × 32 overlap)
denoised_sin_cos = tile_inference(
    model, sin_cos,
    tile_size=restormer_cfg.tile_size,         # 256
    tile_overlap=restormer_cfg.tile_overlap,   # 32
    batch_size=restormer_cfg.batch_size,       # 1 on CPU, 4–8 on GPU
)

# 5. Decode back to complex phase
phase_filtered = sin_cos_decode(denoised_sin_cos)

# 6. Materialise to interferograms/restormer/intf_restormer.zarr
sbas.sync_cube(xr.merge([phase_filtered, corr]), 'intf_restormer')
```

The downstream Steps 14 (SNAPHU), 15 (inversion), 16 (velocity), 17
(PS), 18 (SBAS-vs-PS), 19 (export) all already accept a `passes:` list
and process Goldstein and Restormer outputs identically — no further
code changes are required when Pass B runs.

## 13.4 Acceptance criteria (when Pass B runs)

- `interferograms/restormer/intf_restormer.zarr` exists with shape
  `(145, ny, nx)` matching Pass A's grid.
- Mean correlation per pair after Restormer ≥ Goldstein's mean
  correlation (Restormer should not reduce correlation).
- Per-pair RMSE between Goldstein and Restormer phase ≤ π/2 in
  high-coherence regions (γ ≥ 0.5).
- Velocity at Njintout under Restormer agrees with Goldstein within
  ±2 mm yr⁻¹ (cross-method validation is the science contribution
  of Pass B).

## 13.5 v2 status

**This step is intentionally a no-op for the v2 Foumban thesis run.**

`scripts/restormer.py` exists as a runnable skeleton (imports, model
class, sin/cos encoding) so that any future researcher can drop a GPU
into the workstation and the pipeline picks up automatically.

For the v2 thesis article: the dual A/B framing is preserved in the
methodology section but Pass B results are reported as **future work**
in §7 of the article draft (see `docs/article/article_draft.md`).

---

*Next:* [Step 14 — SNAPHU unwrapping](spec_step14_snaphu.md)
