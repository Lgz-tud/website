---
title: "Examples"
linkTitle: "Examples"
weight: 4
description: "Reproduce the coastal mangrove examples (Treatments A/B/C), spatial gradient, and 25 m GEDI waveforms."
---

All scenarios simulate a 1.0-ha (`4 × 4` plots of `25 × 25 m`) *Avicennia germinans* stand (`Jabowa` / `AvicenniaKiwi`, OpenMP C++ `FON`, periodic boundaries, seed `643879`; paper ensemble: seeds `643879–643883`).

> For a 10–30 s test run, set simulation duration to **50–100 years** in the GUI **Configuration** tab (or in a cloned repo run `uv run --no-sync python examples/run_scenarios.py --smoke`). Use **1,000 years** to match the steady-state table below.

## 1. Scenarios

| Scenario | Forcing &amp; Disturbances | XML File |
| :--- | :--- | :--- |
| **Treatment A** | Constant `35.00 PSU`, no disturbance | [`avicennia-single-species.xml`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/minimal/avicennia-single-species.xml) |
| **Treatment B** | GLORYS12V1 seasonal salinity (mean `36.16 PSU`) | [`avicennia-seasonal-salinity.xml`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/seasonal-salinity/avicennia-seasonal-salinity.xml) |
| **Treatment C** | Treatment B + hurricane (`r = 51 m`) &amp; lightning (`r = 6–12 m`) | [`avicennia-salinity-disturbance.xml`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/salinity-disturbance/avicennia-salinity-disturbance.xml) |

*(Installed via `.zip` or `.whl` without cloning? Download any XML above via **Raw → Save As**; source clones already include `examples/`. Python API users also have these XMLs bundled via `DealerApi.getExampleDirectory("minimal" | "seasonal-salinity" | "salinity-disturbance")`.)*

## 2. Run in the Desktop GUI (`dealer app`)

1. **Treatment A:** Launch `dealer app` (loads Treatment A by default). Click **Prepare XML inputs** → **Preview one step** *(optional)* → **Run experiment**. Switch between **2D crowns**, **3D voxels**, and **CHM**.
2. **Treatment B:** Choose **File → Import experiment…** and select `avicennia-seasonal-salinity.xml` (or fit any coastal box via GLORYS12 under **Configuration**), then click **Prepare XML inputs** → **Run experiment**.
3. **Treatment C &amp; Comparison:** Import `avicennia-salinity-disturbance.xml` via **File → Import experiment…**, run, scrub the timeline to a post-disturbance year in **CHM** / **3D voxels**, and compare **B vs C** side by side under **Comparison** (or from the terminal: `dealer compare DealerData/results/<run_B> DealerData/results/<run_C>`).
4. **Spatial gradient *(optional)*:** From Treatment A, expand **More settings** under **Environment · Salinity** in **Configuration**, enable **Use landscape left/right boundaries**, enter **`0.035`** (left) and **`0.080`** (right, in `kg/kg`, equivalent to `35 → 80 PSU`), and set duration to **500 years** to reproduce the spatial salinity-gradient scenario (archived in [EMS2026](https://github.com/Lgz-tud/EMS2026)).

## 3. Expected Steady-State Results

Stands equilibrate within 250–300 years. Excluding the first **500 years as a spin-up period**, five-seed means (`± SD`) over **Years 500–1,000** are:

| Scenario | Basal Area (m² ha⁻¹) | Stem Density (stems ha⁻¹) | Mean Height (m) |
| :--- | :---: | :---: | :---: |
| **Treatment A** | `28.80 ± 0.21` | `3,306 ± 13` | `3.94 ± 0.01` |
| **Treatment B** | `28.64 ± 0.18` *(−0.6%)* | `3,314 ± 13` | `3.93 ± 0.01` |
| **Treatment C** | `25.15 ± 0.51` *(−12.2% vs B)* | `3,531 ± 36` *(+6.6% vs B)* | `3.77 ± 0.03` |

## 4. Simulated 25 m GEDI Waveforms

From a cloned repository (or after downloading [`examples/lidar_gedi_demo.py`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/lidar_gedi_demo.py)), generate a 3-panel stand, 1 m CHM, and vertical GEDI waveform plot from any finished run (omit `--run` to auto-pick the latest run under `DealerData/results/`; `--backend auto` selects CUDA GPU or CPU automatically; put on one line in Windows PowerShell):

```bash
# Source clone:
uv run --no-sync python examples/lidar_gedi_demo.py --run DealerData/results/<run_id> --year 500 --output gedi_demo.png
# Prebuilt .whl venv (Linux / macOS; on Windows use .\.venv\Scripts\python):
.venv/bin/python lidar_gedi_demo.py --run DealerData/results/<run_id> --year 500 --output gedi_demo.png
```

Steady-state idealized GEDI-scale waveforms (Years 500–1,000, 16 footprints, flat terrain without sensor noise or pulse broadening): Treatment A reaches `RH98 = 19.74 ± 0.03 m`, `RH50 = 12.06 ± 0.06 m`, and `FHD = 2.873 ± 0.004 nats` (Treatment B: `RH98 = 19.69 ± 0.03 m`, `RH50 = 11.94 ± 0.07 m`). Relative to Treatment B, chronic disturbances in Treatment C reduce steady-state `RH50` by `1.70 m` (to `10.24 ± 0.25 m`) and `RH98` by `1.07 m` (to `18.62 ± 0.24 m`); full ensemble summaries are archived in [EMS2026](https://github.com/Lgz-tud/EMS2026).

## 5. Batch Script (`examples/run_scenarios.py`)

Run [`examples/run_scenarios.py`](https://github.com/Lgz-tud/pyMANGA-Dealer/blob/main/examples/run_scenarios.py) inside a cloned `pyMANGA-Dealer` repository (pick one command; replace `<run_id>` with a folder under `DealerData/results/`):

```bash
uv run --no-sync python examples/run_scenarios.py --smoke
uv run --no-sync python examples/run_scenarios.py --slurm-out ./slurm_bundles --parallel 16
uv run --no-sync python examples/run_scenarios.py --gedi-run DealerData/results/<run_id> --stride 10
```
