# Spec Step 20 — End-to-End Orchestration (v2)

**Status:** ✅ Confirmed by NEGOU — 2026-05-10
**Script:** `scripts/run_pipeline.py` (called from `notebooks/18_orchestration.ipynb` or directly)

The single entry point that drives Steps 1–19 end-to-end. Each step is
gated by a `.done` marker so a failed run can resume from the last
completed step. Includes a final acceptance suite that verifies every
gate from every previous spec.

This is the script that delivers the full v2 reproduction in **one
command**:

```bash
MSYS_NO_PATHCONV=1 docker exec pygmtsar python /repo/scripts/run_pipeline.py
```

---

## 20.1 Purpose

| Aspect | Value |
|---|---|
| Inputs | `config/parameters.yaml` + `.env` (ASF credentials in Mode A) |
| Outputs | full v2 pipeline run; `logs/run_pipeline_<timestamp>.log`; `logs/acceptance_report.json` |
| Wall-clock | **~3.5–5 hours total** for a clean Foumban run, end-to-end |
| Memory | varies by step; peaks at ~10 GiB during Steps 9, 15, 17 |
| Disk | ~80 GB total under `output_root` (after the `bursts/extracted/` 42 GB + Step 15 checkpoint 5.7 GB + PS Zarr 8 GB + final results 200 MB) |

## 20.2 Algorithm — orchestration logic

```python
import argparse
import json
import logging
from pathlib import Path
from datetime import datetime, timezone
from scripts._env import load_config, redirect_scratch_to_output_root

# 1. CLI
parser = argparse.ArgumentParser()
parser.add_argument('--from-step', type=int, default=1,
                     help='start at step N (default: 1)')
parser.add_argument('--to-step',   type=int, default=20,
                     help='stop after step N (default: 20)')
parser.add_argument('--mode',      choices=['asf', 'local'], default=None,
                     help='override inventory.source')
parser.add_argument('--pass',      choices=['goldstein', 'restormer'],
                     default='goldstein', help='which filter to run')
parser.add_argument('--force-rerun', action='store_true',
                     help='ignore .done markers and re-run every step')
parser.add_argument('--no-acceptance', action='store_true',
                     help='skip the final acceptance suite')
args = parser.parse_args()

cfg = load_config('config/parameters.yaml')
if args.mode:  cfg['inventory']['source'] = args.mode
redirect_scratch_to_output_root(cfg)

# 2. Map step number → callable
STEPS = {
    1:  ('project_overview',   lambda: None),                          # informational
    2:  ('schema_validation',  validate_parameters_yaml),
    3:  ('aoi_selection',      run_aoi_selection),
    4:  ('asf_query',          run_asf_query        if cfg['inventory']['source'] == 'asf' else _skip),
    5:  ('asf_download',       run_asf_download     if cfg['inventory']['source'] == 'asf' else _skip),
    6:  ('data_inventory',     run_data_inventory),
    7:  ('burst_selection',    run_burst_selection),
    8:  ('dem_orbits',         run_dem_orbits),
    9:  ('preprocessing',      run_preprocessing),
    10: ('sbas_pairs',         run_sbas_pairs),
    11: ('psf',                run_psf),
    12: ('goldstein',          run_goldstein),
    13: ('restormer',          run_restormer        if args.pass_ == 'restormer' else _skip),
    14: ('snaphu',             run_snaphu),
    15: ('inversion',          run_inversion),
    16: ('velocity',           run_velocity),
    17: ('ps_analysis',        run_ps_analysis),
    18: ('sbas_vs_ps',         run_sbas_vs_ps),
    19: ('export',             run_export),
}

# 3. Per-step gating — skip if .done exists, unless --force-rerun
log = logging.getLogger('run_pipeline')
log_path = f'logs/run_pipeline_{datetime.now(timezone.utc):%Y%m%dT%H%M%S}.log'
configure_logging(log_path)

results = {}
for step_n, (name, fn) in sorted(STEPS.items()):
    if step_n < args.from_step or step_n > args.to_step: continue
    done_marker = Path(f'<step_dir>/log/{name}.done')
    if done_marker.exists() and not args.force_rerun:
        log.info(f'  Step {step_n:2d} ({name}) — SKIP (.done exists)')
        results[step_n] = {'status': 'skipped'}
        continue
    log.info(f'  Step {step_n:2d} ({name}) — START')
    t0 = time.monotonic()
    try:
        fn()                                       # runs the step
        elapsed = time.monotonic() - t0
        log.info(f'  Step {step_n:2d} ({name}) — DONE in {elapsed:.1f} s')
        done_marker.write_text(f'{datetime.now(timezone.utc).isoformat()}\nelapsed_sec: {elapsed:.1f}')
        results[step_n] = {'status': 'completed', 'elapsed_sec': elapsed}
    except Exception as exc:
        log.exception(f'  Step {step_n:2d} ({name}) — FAILED')
        results[step_n] = {'status': 'failed', 'error': str(exc)}
        raise                                       # abort pipeline

# 4. Final acceptance suite (Step 20.3)
if not args.no_acceptance:
    acceptance_report = run_acceptance_suite(cfg)
    Path('logs/acceptance_report.json').write_text(json.dumps(acceptance_report, indent=2))
    if acceptance_report['overall_status'] == 'PASS':
        log.info('  ACCEPTANCE: PASS')
    else:
        log.error('  ACCEPTANCE: FAIL')
        for failure in acceptance_report['failures']:
            log.error(f'    - {failure}')
        raise SystemExit(1)
```

## 20.3 Acceptance suite — verifies every gate

The final stage of `run_pipeline.py` runs `scripts/acceptance.py`,
which loads each output file and checks every gate listed in the
spec for that step:

```python
def run_acceptance_suite(cfg) -> dict:
    failures = []

    # Step 6 — inventory
    inv = pd.read_csv('inventory/slc_inventory.csv')
    if (~inv.excluded).sum() != 33:
        failures.append('Step 6: retained scene count != 33')

    # Step 7 — bursts
    bs = pd.read_csv('bursts/burst_selection.csv')
    if set(bs.subswath.unique()) != {'iw2'}:
        failures.append('Step 7: subswath != IW2 only')
    if len(bs) != 99:
        failures.append('Step 7: burst count != 99')

    # Step 10 — pairs
    pl = pd.read_csv('interferograms/pairs_list.csv')
    if not (143 <= len(pl) <= 147):
        failures.append(f'Step 10: pair count {len(pl)} not in [143, 147]')

    # Step 14 — SNAPHU coverage
    ur = json.loads(Path('unwrapped/goldstein/unwrap_report.json').read_text())
    if ur['stack_finite_coverage_pct'] < 65:
        failures.append(f'Step 14: SNAPHU coverage {ur["stack_finite_coverage_pct"]:.1f}% < 65%')
    if ur['stack_n_conncomp'] > 5:
        failures.append(f'Step 14: conncomp count {ur["stack_n_conncomp"]} > 5')

    # Step 16 — Njintout headline numbers
    vel = xr.open_dataset('velocity/goldstein/velocity_linear.nc')
    nj_vel = float(vel.velocity_mm_per_year.sel(
        lat=cfg['export']['njintout_lat'],
        lon=cfg['export']['njintout_lon'],
        method='nearest').values)
    nj_r2 = float(vel.r_squared.sel(...).values)
    if abs(nj_vel - 5.85) > 0.18:
        failures.append(f'Step 16: Njintout velocity {nj_vel:.2f} mm/yr deviates from 5.85 by > 0.18')
    if abs(nj_r2 - 0.35) > 0.05:
        failures.append(f'Step 16: Njintout R^2 {nj_r2:.3f} deviates from 0.35 by > 0.05')

    # Step 18 — SBAS vs PS
    cs = json.loads(Path('velocity_ps/goldstein/comparison_stats.json').read_text())
    if cs['pearson_r'] < 0.7:
        failures.append(f'Step 18: Pearson r {cs["pearson_r"]:.2f} < 0.7')

    # Step 19 — output completeness
    expected_files = [
        'results/goldstein/psfunction.tif',
        'results/goldstein/velocity_goldstein.tif',
        'results/goldstein/velocity_ps_goldstein.tif',
        'results/goldstein/velocity_goldstein.json',
        'results/goldstein/velocity_ps_goldstein.json',
        'results/goldstein/velocity_goldstein.vtk',
        'results/goldstein/velocity_ps_goldstein.vtk',
        'results/goldstein/folium_goldstein.html',
        'results/goldstein/njintout_timeseries_goldstein.png',
        'results/export_manifest.json',
        # ...
    ]
    for f in expected_files:
        if not Path(f).exists():
            failures.append(f'Step 19: missing {f}')

    return {
        'overall_status': 'PASS' if not failures else 'FAIL',
        'failures':       failures,
        'timestamp':      datetime.now(timezone.utc).isoformat(),
    }
```

## 20.4 Authoritative parameters

```yaml
orchestration:
  log_dir:                    "logs"
  log_level_console:          "INFO"
  log_level_file:             "DEBUG"
  done_marker_dir:            "log"          # subdir under each step's output dir
  acceptance_suite:           true           # run by default; CLI --no-acceptance to skip
```

## 20.5 CLI usage examples

```bash
# Full v2 reproduction from scratch (Mode B = local archive, Foumban thesis run)
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py

# Resume from Step 14 after a Step 13 (deferred Restormer) skip
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py --from-step 14

# Force re-run of Step 19 (after editing export.py)
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py --from-step 19 --to-step 19 --force-rerun

# New AOI test in Mode A (auto-download from ASF)
docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py --mode asf --from-step 4

# Fast iteration — skip acceptance suite
MSYS_NO_PATHCONV=1 docker exec pygmtsar \
    python /repo/scripts/run_pipeline.py --no-acceptance
```

## 20.6 Output schema

| File | Format | Content |
|---|---|---|
| `logs/run_pipeline_<UTC>.log` | text | per-step START / DONE / FAIL with timestamps; DEBUG trace; final acceptance summary |
| `logs/acceptance_report.json` | JSON | `{"overall_status": "PASS|FAIL", "failures": [...], "timestamp": ...}` |
| `<step_dir>/log/<name>.done` | text | written after each step succeeds; contains UTC timestamp + elapsed seconds |

## 20.7 Resumability

Every step writes `<step_dir>/log/<step_name>.done` on success.
On re-run, the orchestrator skips any step whose `.done` exists. To
force a re-run of a specific step, either pass `--force-rerun` (re-runs
all steps in the range) or delete the corresponding `.done` marker.

This makes the pipeline **fully resumable across crashes, network
outages, laptop sleep, or Windows updates**. The cost is that the `.done`
marker is a *trust* signal — if a step's output files are corrupted
but the marker is present, the orchestrator will skip the step. The
v2 acceptance suite catches this case post-run (it verifies output
content, not just `.done` presence).

## 20.8 KNOWN PITFALLS

| ❌ Don't | ✅ Do |
|---|---|
| Run without `MSYS_NO_PATHCONV=1` from Git Bash | The `/repo/...` path inside `docker exec` gets mangled to `C:/Program Files/Git/repo/...` and the script fails to find itself |
| Hard-code paths in step functions | Each step function reads `parameters.yaml` and resolves paths relative to `output_root` |
| Trust `.done` markers blindly after editing a step's script | Either delete the marker or pass `--force-rerun`; the orchestrator does not check timestamps |
| Run the acceptance suite before all steps complete | Acceptance fails noisily if intermediate outputs are missing — only run after `--from-step 1 --to-step 20` is complete |
| Set `--from-step 5` when `inventory.source: "local"` | Step 5 (ASF download) is automatically skipped in Mode B; the orchestrator detects this and logs "SKIP (Mode B)" |
| Forget to `chmod +x` the script | On Windows the bash command-line invocation works fine via `python /repo/...`; no chmod needed |

## 20.9 Validation gates

- `logs/run_pipeline_*.log` exists with one line per step listing
  START + DONE + elapsed seconds.
- `logs/acceptance_report.json` shows `overall_status: PASS`.
- Total wall-clock for a clean run is ≈ **3.5–5 h** (varies with
  workstation load and ASF bandwidth in Mode A).
- Total disk used under `<output_root>/` is ≈ **80 GB**.
- Every step that produced an output has its `.done` marker.

## 20.10 Notebook conventions

`notebooks/18_orchestration.ipynb`:

- Cell 1: Pre-flight checks — Docker container alive, conda env
  importable on host, `parameters.yaml` parses, `.env` loaded, free
  disk on D: ≥ 100 GB.
- Cell 2: `!docker exec pygmtsar python /repo/scripts/run_pipeline.py`
  (with appropriate flags).
- Cell 3: Display final `logs/acceptance_report.json` inline.
- Cell 4: Display the Folium HTML inline.
- Cell 5: Display fig 31 (Njintout time series with event markers).

---

## 20.11 What "v2 done" means

The v2 pipeline is **complete and accepted** when:

1. `python /repo/scripts/run_pipeline.py` runs from Step 1 to Step 19
   end-to-end without a single uncaught exception.
2. The final acceptance suite reports `overall_status: PASS` with zero
   failures.
3. The Njintout headline numbers reproduce v1 within tolerance:
   - Linear LOS velocity: **+5.85 mm yr⁻¹ ± 0.18**
   - Cumulative LOS displacement: **+8.57 mm ± 0.26**
   - Linear R²: **0.35 ± 0.05**
4. The new v2 PS layer produces ≥ 1000 high-coherence pixels with
   Pearson r ≥ 0.7 against SBAS.
5. Every output file from §11 of `PROJECT_DESCRIPTION.md` is present
   in `results/goldstein/` and listed in `export_manifest.json`.

When all five hold, the v2 thesis run is reproducible end-to-end and
the article in `docs/article/article_draft.md` can be finalised
against these outputs.

---

*End of v2 specifications. The full pipeline is defined by the 20
specs in `docs/v2_specs/` plus the design document
`docs/PROJECT_DESCRIPTION.md`. Implementation begins at Step 1 with
the standard 3–5 line spec summary + confirmation rhythm.*
