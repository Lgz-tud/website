---
title: "Desktop GUI & Animations"
linkTitle: "Desktop GUI"
weight: 3
description: "Desktop workbench controls, live 2D/3D/CHM views, runtime diagnostics (Dispatch, Inspector, Event log, Console), and multi-panel animation export (up to 7 synchronized views)."
---

## Launch

| Install Method | How to Launch |
| :--- | :--- |
| **Universal `.zip` bundle** | Double-click the Desktop / Applications shortcut, or run `dealer app` |
| **Single `.whl` (`.venv`)** | Windows: `.\.venv\Scripts\dealer app` · Linux / macOS: `.venv/bin/dealer app` |
| **Source clone (`--gui`)** | `uv run --no-sync dealer app` |

To open an existing run directly without re-running, append `--run DealerData/results/<run_id>` (e.g., `dealer app --run DealerData/results/<run_id>`).

## Workbench Layout

### Top Bar &amp; Workspace Modes
- **Modes:** **Workbench** (configure, run, monitor), **Files** (read/edit project XML and CSV/TSV tables, preview Parquet and export to CSV, inspect GeoTIFF/GeoJSON/NetCDF metadata; does not load XML into Workbench), and **Comparison** (side-by-side tables of species counts and changed settings at shared timestamps).
- **Menu bar:** **File → Import experiment…** (load an external XML into Workbench) and **Settings → Language** (`English` / `Deutsch` / `中文`).
- **Toolbar:** **Prepare XML inputs**, **Preview one step**, **Run experiment** / **Stop run**, **MP4 / GIF** live recording toggle, **GPU / CPU** status, and light/dark theme toggle.

### Left Panel (Experiment Setup)
| Tab | Controls |
| :--- | :--- |
| **Configuration** | Growth model (`Bettina` / `Jabowa`), species parameters, population groups, plot grid (`Rows × columns`, plot size, per-plot overrides), and environmental forcing (constant, spatial gradient, online GLORYS12V1 fit, or local CSV). |
| **Events** | Stochastic or manual hurricane/lightning footprints and decoupled mortality rules. |
| **Output &amp; Execution** | CSV output interval, **Visualization stride** (default `10`), **Local processes** (auto-recommended from CPU cores and available RAM, up to `cpu_count // 2`, max `16`), **Export Slurm bundle**, and 3D voxel display settings. |

Full XML-to-widget mapping: [parameter-exposure-matrix.md](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/docs/parameter-exposure-matrix.md).

### Center &amp; Right Panels (Spatial Views &amp; Stand Monitors)
- **Spatial views:** **2D crowns**, **3D voxels** (interactive GPU/CPU), and **CHM** (1 m canopy height) with a timeline slider, disturbance markers, **Follow latest**, and **Playback / export**.
- **Stand monitors:** Live **Trees by species**, **Basal area (m²/ha)**, **Tree height (m)** (mean / P95 / max), and **DBH distribution (Stems)**.

### Bottom Operational Drawer (Runtime Diagnostics &amp; Console)
| Tab | Purpose |
| :--- | :--- |
| **Dispatch (`Local dispatch`)** | Live card-dealing view of per-plot states (`Running`, `Between turns`, `Finished`), active worker slots (`Plots → Dealer → Slots`), `Snapshots → Voxels → Display` pipeline timing, and **Disturbance trace** (inspect intersecting plots, mortality counts, and jump directly to before/after frames). |
| **Inspector** | Loaded run metadata: **Run status**, per-plot receipts and model times, **Frame details**, and frozen **Sources** (upstream `pyMANGA` commit and input provenance). |
| **Event log** | Timestamped chronological log of preparation, plot scheduling, snapshot synchronization, voxel builds, and warnings/errors. |
| **Console** | Embedded interactive **Python** console inside the project environment (call `DealerApi` live) plus raw **Run log**. |

## Video 1: Interactive Workbench

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <video class="w-100 rounded d-block" controls preload="metadata" poster="/pictures/pymanga_dealer/video_s1_poster.jpg">
    <source src="/pictures/pymanga_dealer/video_s1_workbench_web.mp4" type="video/mp4">
  </video>
  <figcaption class="mt-2 small text-muted">
    <strong>Video 1:</strong> 1.0-ha (16-plot) 1,000-year mangrove run in the desktop workbench.
  </figcaption>
</figure>

## Video 2: 6-Panel Animation Export

Toggle **MP4 / GIF** in the toolbar during a run, use **Playback / export**, or export from a terminal (replace `<run_id>` with a folder under `DealerData/results/`; use `--voxel-backend cpu` on macOS or systems without an NVIDIA CUDA GPU; put on one line in Windows PowerShell):

```bash
dealer export DealerData/results/<run_id> \
  --from-year 0 --to-year 1000 --frame-stride 10 \
  --figures voxels crowns chm counts basal height \
  --layout combined --format mp4 --fps 25 --voxel-backend gpu
```

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <video class="w-100 rounded d-block" controls preload="metadata" poster="/pictures/pymanga_dealer/video_s2_poster.jpg">
    <source src="/pictures/pymanga_dealer/video_s2_live_export_web.mp4" type="video/mp4">
  </video>
  <figcaption class="mt-2 small text-muted">
    <strong>Video 2:</strong> Native 6-panel synchronized export (0–1,000 yr).
  </figcaption>
</figure>
