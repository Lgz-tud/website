---
title: "Installation"
linkTitle: "Installation"
weight: 1
description: "Install pyMANGA-Dealer via universal ZIP bundle, single wheel with uv, or source build."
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

Each [GitHub Release](https://github.com/Lgz-tud/pyMANGA-Dealer/releases) ships **2 universal files** bundling `Dealer`, upstream `pyMANGA` (precompiled OpenMP C++ backends), and `LiDARSimGPU`—no compiler or pre-installed Python needed:

| Platform | Prebuilt (`.zip` / `.whl`) | Source Build (`tools/install_pymanga.py`) |
| :--- | :--- | :--- |
| **Windows 10/11 (x64)** | Supported (auto-detects NVIDIA CUDA or CPU) | Git, CMake, MSVC C++17, `uv` |
| **macOS 14+ (`arm64`)** | Supported (bundles `libomp.dylib`, CPU) | `brew install git cmake llvm libomp`, `uv` (also Intel / macOS &lt; 14) |
| **Linux / WSL2 (`x86_64`)** | **`glibc ≥ 2.39`** (Ubuntu 24.04+) | Any Linux / Slurm HPC (`glibc < 2.39`, Rocky 8/9, Ubuntu 22.04) |

## 1. Universal Bundle (`.zip` — Desktop)

Download `pyMANGA-Dealer-<version>-universal.zip` (~2.4 MB) from [GitHub Releases](https://github.com/Lgz-tud/pyMANGA-Dealer/releases), **extract the entire ZIP to a normal folder first** (do not run from inside the ZIP preview), then run your OS launcher (creates an isolated Python 3.13 environment, auto-detects GPU vs CPU PyTorch, and runs `dealer check`):

- **Windows x64:** Double-click `Install_Windows.bat` (creates Desktop / Start Menu shortcuts and registers `dealer`)
- **macOS 14+ (`arm64`):** Double-click `Install_macOS.command` (or run `bash Install_macOS.command` in Terminal; creates `~/Applications/pyMANGA-Dealer.app` and `~/.local/bin/dealer` — open a new terminal or ensure `~/.local/bin` is on `PATH`)
- **Linux / WSL2 (`glibc ≥ 2.39`):** Inside the extracted folder, run `bash install_linux.sh` (optional flags: `--no-gui`, `--cpu`, `--gpu`; registers `~/.local/bin/dealer`)

## 2. Single Universal Wheel via `uv` (`.whl`)

Download `pymanga_dealer-<version>-py3-none-any.whl` (~2.4 MB) from [GitHub Releases](https://github.com/Lgz-tud/pyMANGA-Dealer/releases). `--torch-backend=auto` automatically detects your NVIDIA CUDA driver or installs CPU / macOS PyTorch (omit `[gui]` for headless CLI + API only, or pass `--torch-backend=cpu` to force CPU):

<details class="dealer-details" open>
  <summary>Windows (PowerShell)</summary>

```powershell
# 1. Install uv (skip if already installed)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
$env:Path = "$HOME\.local\bin;$env:Path"

# 2. Create a clean workspace and Python 3.13 environment
mkdir -Force "$HOME\pymanga-dealer" | Out-Null; cd "$HOME\pymanga-dealer"
uv venv --python 3.13

# 3. Install the downloaded wheel (adjust path if not in Downloads; omit `[gui]` for CLI + API only)
uv pip install --python .venv --torch-backend=auto "$HOME\Downloads\pymanga_dealer-0.1.0-py3-none-any.whl[gui]"

.\.venv\Scripts\dealer check
.\.venv\Scripts\dealer app   # requires [gui]
```

</details>

<details class="dealer-details">
  <summary>Linux / WSL2 (glibc ≥ 2.39) &amp; macOS 14+ (arm64)</summary>

```bash
# 1. Install uv (skip if already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"

# 2. Create a clean workspace and Python 3.13 environment
mkdir -p ~/pymanga-dealer && cd ~/pymanga-dealer
uv venv --python 3.13

# 3. Install the downloaded wheel (adjust path if not in Downloads; omit `[gui]` for CLI + API only)
uv pip install --python .venv --torch-backend=auto "$HOME/Downloads/pymanga_dealer-0.1.0-py3-none-any.whl[gui]"

.venv/bin/dealer check
.venv/bin/dealer app   # requires [gui]
```

</details>

## 3. Source Build (HPC / Older Linux / Developers)

Requires Git, CMake, an OpenMP C++17 compiler, and [`uv`](https://docs.astral.sh/uv/getting-started/installation/) (no `sudo` needed on HPC).

```bash
# 1. Load build tools and install uv (skip uv install if already available)
# HPC:    module load git cmake gcc
# Ubuntu: sudo apt install -y git cmake build-essential
# macOS:  brew install git cmake llvm libomp
curl -LsSf https://astral.sh/uv/install.sh | sh   # or: pip install --user uv
export PATH="$HOME/.local/bin:$PATH"

# 2. Clone and build (choose CLI+API OR add --gui for Desktop GUI)
git clone https://github.com/Lgz-tud/pyMANGA-Dealer.git
cd pyMANGA-Dealer
uv run --no-project --python 3.13 python tools/install_pymanga.py
# Or include Desktop GUI:
# uv run --no-project --python 3.13 python tools/install_pymanga.py --gui

# 3. Verify (always pass --no-sync inside a source clone)
uv run --no-sync dealer check
```

*(Windows source build: install Git, CMake, MSVC C++17 Build Tools, and `uv` via `irm https://astral.sh/uv/install.ps1 | iex` + `$env:Path = "$HOME\.local\bin;$env:Path"`, then run steps 2–3 in PowerShell.)*

<details class="dealer-details">
  <summary>Installer Flags &amp; Direct pyMANGA Usage</summary>

Flags for `tools/install_pymanga.py`: `--gui`, `--gpu` / `--cpu`, `--pymanga-channel {official,latest}`, `--pymanga-repo <url>`, `--pymanga-ref <ref>`, `--lidarsim-ref <ref>`, `--build-only`. Set `UV_PROJECT_ENVIRONMENT=/path/to/venv` to install outside the repository.

Direct upstream `pyMANGA` inside the same environment:

```python
from pymanga import Model, SOURCE_COMMIT, run_project
model = run_project("/absolute/path/to/project.xml")
```

</details>

## 4. Quick Test

Replace `dealer` below according to your install method:

| Install Method | Command to Use |
| :--- | :--- |
| **Universal `.zip` bundle** | `dealer` |
| **Single `.whl` (`.venv`)** | Windows: `.\.venv\Scripts\dealer` · Linux / macOS: `.venv/bin/dealer` |
| **Source clone** | `uv run --no-sync dealer` |

```bash
dealer check                                         # Verify OS, OpenMP C++, GPU, GUI
dealer example --output experiment.xml               # Write canonical 16-plot (1,000-yr) XML
dealer preview --config experiment.xml --workers 4   # Fast 1-step check (seconds)
dealer run --config experiment.xml --workers 4       # Full 1,000-yr run (~1-3 min) -> DealerData/results/<run_id>/
```
