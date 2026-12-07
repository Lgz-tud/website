---
title: "CLI, Python API & HPC"
linkTitle: "CLI & Python API"
weight: 2
description: "dealer CLI commands, DealerApi coupling interface, XML/CSV schemas, Slurm HPC bundles, and LiDAR forward modeling."
---

<style type="text/css">
  .dealer-details summary {
    color: #ffffff;
    background: #00305E;
    padding: 0.4rem 0.75rem;
    border-radius: 3px;
    cursor: pointer;
    font-weight: 600;
    margin-bottom: 0.6rem;
  }
  .dealer-details {
    margin-bottom: 0.8rem;
  }
</style>

## 1. CLI (`dealer`)

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <img src="/pictures/pymanga_dealer/demo_cli.gif" class="w-100 rounded d-block" alt="pyMANGA-Dealer CLI Demo">
  <figcaption class="mt-2 small text-muted">
    <strong>CLI Demo:</strong> Left: <code>dealer</code> CLI commands and JSON outputs (no terminal plotting). Right: corresponding on-disk landscape, stand, and Slurm artifacts.
  </figcaption>
</figure>

How to invoke `dealer` depends on your installation method:

| Install Method | Command to Use |
| :--- | :--- |
| **Universal `.zip` bundle** | `dealer` |
| **Single `.whl` (`.venv`)** | Windows: `.\.venv\Scripts\dealer` · Linux / macOS: `.venv/bin/dealer` |
| **Source clone** | `uv run --no-sync dealer` |

Available `dealer` subcommands (run `dealer --version` to print the installed version):

| Subcommand | `[gui]` | Function |
| :--- | :---: | :--- |
| `dealer check` | No | Verify OS, OpenMP C++ backends, GPU, and `[gui]` (`--json`, `--require-native`). |
| `dealer example` | No | Write baseline XML (`--output`, `--model {Bettina,Jabowa}`). |
| `dealer prepare` | No | Validate XML, freeze inputs, generate per-plot projects + `run-plan.json`. |
| `dealer run` | No | Execute XML (`--config`) or plan (`--plan`) locally (`--workers`, `--threads`, `--interleave-snapshots`, `--record-dispatch`). |
| `dealer preview` | No | Run step 1 across plots (`--config`, `--workers`, `--threads`). |
| `dealer slurm` | No | Export Slurm job-array bundle without submitting (`--plan`, `--output`, `--partition`, `--account`, `--time`, `--mem`, `--cpus-per-task`, `--parallel`). |
| `dealer array-task` | No | Run one plot inside a Slurm array task (called by `run-array.sbatch`). |
| `dealer collect` | No | Verify receipts and assemble synchronized outputs from a Slurm bundle. |
| `dealer compare` | No | Compare living tree counts by species and configuration differences between two runs: `dealer compare <run_a> <run_b> [--time-s <sec>]`. |
| `dealer salinity-fit` | No | Fit GLORYS12V1 coastal salinity (`fixed`, `annual`, `annual_semiannual`) and inject `<salinity_source>` into XML. |
| `dealer app` | Yes | Launch desktop workbench (`--run <dir>`). |
| `dealer export` | Yes | Export synchronized MP4/GIF animations (`--frame-stride`, default `10`; pass `--voxel-backend cpu` without NVIDIA CUDA). |

## 2. Python API (`Dealer.DealerApi`)

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <img src="/pictures/pymanga_dealer/demo_api.gif" class="w-100 rounded d-block" alt="DealerApi Python and GPU LiDAR Forward Modeling Demo">
  <figcaption class="mt-2 small text-muted">
    <strong>Python API Demo:</strong> Left: pure-data <code>DealerApi</code> calls returning tables, rasters, and waveform arrays. Right: visualization of the returned stand, 1 m CHM, and vertical GEDI waveforms.
  </figcaption>
</figure>

Couple external environmental or remote-sensing models directly in Python:

```python
from Dealer import DealerApi

config = DealerApi.createBaseline("Jabowa")   # or DealerApi.loadConfigFile("experiment.xml")
# Optional external CSV (e.g. rows: time_s,left,right / 0,35.0,35.0 / 31557600000,35.0,35.0);
# omit this block to run directly with the built-in constant 35.00 PSU baseline.
config["salinity_source"] = {
    "mode": "local_csv",
    "path": "hydro_model_salinity.csv",   # UTF-8 CSV: time_s,left,right
    "unit": "PSU",                        # kg/kg, g/kg, or PSU -> 0-1 kg/kg
    "quantity": "porewater",
}
plan = DealerApi.prepareExperiment(config)
run = DealerApi.runExperiment(plan, workers=4)
trees = DealerApi.loadResults(run["run_dir"])
frame, meta = DealerApi.loadLiveFrame(DealerApi.readLiveState(run["run_dir"]))
```

<details class="dealer-details">
  <summary>Public API (<code>Dealer.DealerApi.__all__</code>, 33 exports)</summary>

- **Config &amp; XML:** `createExperiment`, `createBaseline`, `getExampleDirectory`, `loadConfigFile`, `saveConfigFile`, `readExperimentXml`, `writeExperimentXml`, `experimentToXml`, `xmlToExperiment`, `validateExperiment`, `prepareExperiment`
- **Forcing:** `fitSalinityFromCoordinates`
- **Execution:** `runExperiment`, `runInitializationPreview`, `exportSlurmBundle`, `runArrayTask`, `collectBundle`
- **Results:** `readRun`, `readResultConfig`, `loadResults`, `readLiveState`, `loadLiveFrame`, `selectVisualizationTimes`, `summarizeStand`, `getPopulationSeries`, `getStandSeries`, `compareRuns`
- **3D &amp; LiDAR:** `buildCanopyHeight`, `buildVoxelScene`, `loadCachedScene`, `simulatePointCloud`, `simulateGediWaveforms`, `computeWaveformMetrics`

</details>

## 3. Data Contracts

| Artifact | Schema &amp; Units | Validation |
| :--- | :--- | :--- |
| `<DealerExperiment>` XML | Plot grid (m), calendar (s), species, growth model (`Bettina` / `Jabowa`), resources, forcing, disturbances | XML configuration check, single growth model, atomic write |
| External forcing CSV | `time_s,left,right`; `kg/kg`, `g/kg`, or `PSU` → `0–1 kg/kg` | Strictly increasing `time_s` over `[t_start, t_end]`, frozen copy + SHA-256 |
| `events.csv` + `<disturbance_effects>` | `event_id,year,type,cx,cy,radius` (m); decoupled mortality rules | Isolated `PCG64` stream, pre-launch SHA-256 |
| `run-plan.json` / `receipt.json` | Plot paths, final time, upstream commit, snapshot inventory | Commit + per-snapshot verification |
| `voxels.parquet` | `X, Y, Z, LAD, LAI, TreeID, Species, plot_id` *(with `include_owners=True`)* | Content-addressed cache key |

See [parameter-exposure-matrix.md](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/docs/parameter-exposure-matrix.md) for full XML-to-parameter coverage and [`avicennia-single-species.xml`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/minimal/avicennia-single-species.xml) for a complete runnable configuration file.

## 4. Parallelism &amp; Optional Slurm HPC

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <img src="/pictures/pymanga_dealer/fig2_workflow_parallelism.png" class="w-100 d-block" alt="Two-layer OpenMP and multi-plot Slurm parallelism">
  <figcaption class="mt-2 small text-muted">
    <strong>Figure 2:</strong> Two-layer parallelism (outer plot concurrency + inner OpenMP C++ backends), common-frame synchronization, and LiDAR forward modeling.
  </figcaption>
</figure>

Local runs use `dealer run --workers N --threads 1` (allocate cores to outer plots first; use multiple threads only for much larger or denser single plots). For Linux HPC clusters with Slurm, `dealer slurm` exports ready-to-submit scripts without auto-submitting:

```bash
# 1. Prepare a frozen plan from your XML (Bash/WSL; PowerShell: $PLAN = dealer prepare --config experiment.xml)
PLAN=$(dealer prepare --config experiment.xml)

# 2. Export portable Slurm job-array bundle (replace <partition> with your cluster partition)
dealer slurm --plan "$PLAN" --output slurm_bundle \
  --partition <partition> --time 04:00:00 --mem 8G --cpus-per-task 1 --parallel 16

# 3. Upload slurm_bundle to your cluster and submit (choose DEALER_ROOT for source clone OR DEALER_PYTHON for wheel venv):
export DEALER_ROOT=/cluster/path/to/pyMANGA-Dealer
# export DEALER_PYTHON=/cluster/venv/bin/python
(cd slurm_bundle && sbatch run-array.sbatch)

# 4. After all array tasks finish on the cluster, verify receipts and assemble results:
dealer collect --bundle slurm_bundle
```

## 5. 3D Canopy Voxels &amp; LiDAR Waveforms

```python
import numpy as np
from Dealer import DealerApi

# Load latest synchronized frame from any completed run (set backend="cpu" without NVIDIA CUDA)
run_dir = "DealerData/results/<run_id>"
run = DealerApi.readRun(run_dir)
frame, _ = DealerApi.loadLiveFrame(DealerApi.readLiveState(run_dir))
bounds = (0.0, 100.0, 0.0, 100.0)
voxel_options = {"vxl_per_sqm": 4, "lad_value": 1.3, "stems": False, "ground": False}
scene = DealerApi.buildVoxelScene(frame, bounds, backend="gpu", voxel_options=voxel_options, include_owners=True)
chm = DealerApi.buildCanopyHeight(scene, run["plots"])
point_cloud = DealerApi.simulatePointCloud(scene, backend="gpu", scan_options={"P0_AGR": 0.88, "P0_GR": 0.0, "k": 0.06})
gedi = DealerApi.simulateGediWaveforms(
    scene, np.array([[12.5, 12.5], [37.5, 12.5]]), backend="gpu",
    waveform_options={"diameter": 25.0, "binwidth": 1.0, "k": 0.20, "sd": 6.25, "VG_ratio": 2.5, "z_range": (0.0, 50.0)},
)
print(gedi["metrics"])
```
