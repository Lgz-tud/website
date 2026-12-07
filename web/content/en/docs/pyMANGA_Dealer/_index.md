---
title: "pyMANGA-Dealer"
linkTitle: "pyMANGA-Dealer"
weight: 6
description: "Multi-plot forest orchestration, model coupling, HPC execution, and 3D LiDAR forward modeling for pyMANGA."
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

**pyMANGA-Dealer** extends [pyMANGA](https://github.com/pymanga/pyMANGA) from single-plot runs to multi-plot forest landscapes, coupling external environmental forcing, cross-plot disturbances, parallel and HPC execution, and GPU-accelerated 3D canopy and LiDAR simulation ([LiDARSimGPU](https://github.com/Lgz-tud/LiDARSimGPU)) from one unified XML file. The preview below and the [Examples](examples/) guide illustrate this workflow on a coastal mangrove forest (*Avicennia germinans*).

[GitHub](https://github.com/Lgz-tud/pyMANGA-Dealer) · [Releases](https://github.com/Lgz-tud/pyMANGA-Dealer/releases) · [EMS2026](https://github.com/Lgz-tud/EMS2026) · [LiDARSimGPU](https://github.com/Lgz-tud/LiDARSimGPU) · `v0.1.0` · Python 3.13 · GPL-3.0-or-later

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <img src="/pictures/pymanga_dealer/demo_ui.gif" class="w-100 rounded d-block" alt="pyMANGA-Dealer Desktop Workbench Demo">
  <figcaption class="mt-2 small text-muted">
    <strong>Preview:</strong> Interactive desktop workbench running a synchronized 16-plot (1.0 ha) mangrove landscape (3D voxels, 2D crowns, 1 m CHM, and live stand monitors).
  </figcaption>
</figure>

<figure class="border rounded p-2 bg-white my-3 td-max-width-on-larger-screens">
  <img src="/pictures/pymanga_dealer/fig1_software_architecture.png" class="w-100 d-block" alt="pyMANGA-Dealer layered architecture">
  <figcaption class="mt-2 small text-muted">
    <strong>Figure 1:</strong> Layered architecture pairing three user interfaces (CLI, Python API, optional desktop GUI) and core orchestration libraries (<code>ExperimentLib</code>, <code>ExecutionLib</code>, <code>ResultLib</code>) with upstream <code>pyMANGA</code> (<code>DisturbanceLib</code> and OpenMP C++ <code>ResourceLib</code>) and <code>LiDARSimGPU</code>.
  </figcaption>
</figure>

<details class="dealer-details">
  <summary>Glossary</summary>

- **Growth models (`Bettina` / `Jabowa`):** Single-tree growth models currently implemented in `pyMANGA`; each XML experiment selects one.
- **`Merge`:** `pyMANGA` below-ground resource module combining multiple drivers (e.g., `FON` competition + `FixedSalinity`) into one resource factor.
- **Slurm job array:** Optional batch scripts exported by `dealer slurm` for Linux HPC clusters; local runs use the GUI or `dealer run`.
- **Common-frame sync:** Landscape frames at time *t* are published only after all plots finish *t* (or record a terminal extinction receipt).
- **LiDAR waveforms:** Idealized 25 m large-footprint vertical canopy energy profiles simulated from 3D voxels on flat terrain (`RH50`, `RH98`, `FHD`).

</details>

<details class="dealer-details">
  <summary>Citation</summary>

- **pyMANGA-Dealer (v0.1.0):** Liu, G. (2026). https://github.com/Lgz-tud/pyMANGA-Dealer
- **pyMANGA:** Wimmler et al. (2024). *Environmental Modelling &amp; Software*, 174, 105973. https://doi.org/10.1016/j.envsoft.2024.105973
- **LiDARSimGPU (v0.2.0):** Liu, G. (2026). Zenodo. https://doi.org/10.5281/zenodo.24783449
- **Virtual-forest LiDAR:** Liu et al. (2027). *Ecological Modelling*, 524, 111904. https://doi.org/10.1016/j.ecolmodel.2026.111904 · Knapp et al. (2018). *Remote Sensing of Environment*, 205, 199–209. https://doi.org/10.1016/j.rse.2017.11.018

</details>
