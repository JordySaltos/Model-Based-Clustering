# =============================================================================
# README.md
# =============================================================================

# MLC-CUB Analysis of University Satisfaction

[![R](https://img.shields.io/badge/R-%E2%89%A54.2-276DC3?logo=r&logoColor=white)](https://www.r-project.org/)
[![Output: HTML](https://img.shields.io/badge/output-HTML-success)]()

Model-based clustering of university satisfaction data under response uncertainty, using **MLC-CUB** (Multivariate Latent Class CUB) models. The repository contains the full report (theory, empirical analysis and a reproducible simulation study), its pre-rendered HTML version and all the figures and tables it produces.

---

## Table of contents

- [Overview](#overview)
- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [What the analysis does](#what-the-analysis-does)
- [Results](#results)
- [Data](#data)
- [Reproducibility notes](#reproducibility-notes)
- [Citation](#citation)
- [License](#license)

---

## Overview

This project applies the **MLC-CUB** family of models to the `univer` dataset (student evaluations of the orientation services of the University of Naples Federico II, five ordinal items on a 1–7 scale). Each answer is modelled as a mixture of a **feeling** component (shifted binomial, measured by $1-\xi$) and an **uncertainty** component (discrete uniform, measured by $1-\pi$); respondents are grouped into latent classes and, within a class, the items are conditionally independent. Three complementary parts are included:

1. **Theory** — the CUB and MLC-CUB models, estimation by the EM algorithm, model selection by BIC and the identifiability problem.
2. **Empirical analysis** — model selection by BIC, stability of the chosen $K = 5$ partition via bootstrap ARI, cluster characterisation, observed vs theoretical fit and an NMDS projection.
3. **Simulation study** — recovery of the number of latent classes $K$ and of the parameters $(\xi, \pi)$ under a known 2-class model, across sample sizes $n \in \{100, 500, 1000\}$, with and without noise contamination.

Everything is driven by a single R Markdown document that installs its own dependencies, renders the report, and saves every figure and table to `results/`.

---

## Repository structure

```
.
├── MLCCUB_Results_Simulation_Final.Rmd           # the report (single entry point)
├── MLCCUB_Results_Simulation_Final.html          # pre-rendered report
├── requirements.txt                               # R package dependencies
├── install.R                                      # optional bulk installer
├── CUBClustR_1.0.0.tar.gz                         # local package (not on CRAN)
├── CUBClustR_1.0.0/                               # unpacked package source (with its vignette)
├── results/                                       # all generated outputs
│   ├── BIC_summary.csv
│   ├── sim_K_recovery_BIC.csv
│   ├── sim_results.rds
│   ├── 01_BIC_trend.png
│   ├── 02_identifiability_ARI.png
│   ├── 03_cluster_parameter_space.png
│   ├── 04_observed_vs_theoretical_fit.png
│   ├── 05_NMDS_clusters.png
│   ├── 06_sim_ARI_boxplots.png
│   ├── 07_sim_xi_estimates.png
│   ├── 08_sim_pi_estimates.png
│   ├── 07b_sim_xi_estimates_noise.png
│   └── 08b_sim_pi_estimates_noise.png
├── README.md
├── LICENSE
└── .gitignore
```

---

## Requirements

- **R** ≥ 4.2
- **C/C++ toolchain** to compile `CUBClustR` from source:
  - Windows: [Rtools44 or Rtools45](https://cran.r-project.org/bin/windows/Rtools/) matching your R version (Rtools45 for R 4.5 and 4.6). The report activates Rtools if it is installed, but it does not install it.
  - macOS: Xcode Command Line Tools (`xcode-select --install`)
  - Linux: `build-essential` (or equivalent)
- All R packages listed in [`requirements.txt`](requirements.txt). The `.Rmd` installs them automatically on first run (internet connection required).
- `CUBClustR_*.tar.gz` must be in the **same folder** as the `.Rmd`.

---

## Quick start

### Option A — Render in RStudio

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-user>/<repo-name>.git
   cd <repo-name>
   ```
2. Open `MLCCUB_Results_Simulation_Final.Rmd` in RStudio.
3. Click **Knit** (or press `Ctrl/Cmd + Shift + K`).

The first run can take **around an hour or more on a single core** (indicative), because it compiles `CUBClustR` and runs the parallel simulation (100 datasets × 6 configurations); with several cores it is considerably faster. Subsequent runs use the cached `results/sim_results.rds` and only take the time of the analysis itself.

For a **fast test run**, set `QUICK <- TRUE` in the `setup` chunk at the top of the `.Rmd` (20 simulated datasets per configuration instead of 100), and set it back to `FALSE` for the full study.

### Option B — Render from the shell

Run it from the project folder:

```bash
Rscript -e 'rmarkdown::render("MLCCUB_Results_Simulation_Final.Rmd")'
```

### Option C — Install dependencies only

```bash
Rscript install.R
```

---

## What the analysis does

| § | Step | Tool |
|---|------|------|
| 1–2 | Introduction, notation and theory: CUB, MLC-CUB, EM, BIC, identifiability | — |
| 3 | Install / activate environment | `CUBClustR`, `CUB`, `ggplot2`, `vegan` |
| 4 | Load `univer`, keep 5 ordinal items (1–7, columns 8–12) | `CUB::univer` |
| 5 | Select $K = 1,\dots,7$ by BIC | `compare_MLCCUB_models()` |
| 6 | Bootstrap stability of the $K=5$ partition (ARI, `n_boot = 10`) | `check_identifiability()` |
| 7 | Cluster characterisation in the $(\xi, \pi)$ plane; observed vs theoretical fit | `plot_MLCCUB_clusters()`, `plot_CUB_fit()` |
| 8 | NMDS projection (Manhattan, 800 respondents) | `vegan::metaMDS()` |
| 9 | Simulation: design, cluster recovery (ARI and choice of $K$) and parameter recovery | custom generators + `mclust::adjustedRandIndex()` |

All figures use a consistent custom colour palette and are exported at 300 dpi to `results/`.

---

## Results

Pre-rendered outputs are committed under `results/` and in the HTML report, so the figures can be inspected without running the code. A short summary:

- **Model selection.** The BIC reaches its minimum at $K = 5$ (28 221.6; $K = 4$: 28 294.1, $K = 6$: 28 241.3), the value reported in the paper.
- **Stability.** The bootstrap ARI distribution of the $K = 5$ partition is shown in `02_identifiability_ARI.png`. Only 10 resamples are used to save time; the paper uses 100.
- **Simulation.** The BIC recovers $K = 2$ in 100 % of the datasets for $n \ge 500$, with and without noise; for $n = 100$ the recovery is 81 % without noise and 60 % with noise. Contamination also inflates the dispersion of the parameter estimates, and $\pi$ is the hardest parameter to estimate.
- **Oracle.** The classifier with the true parameters attains ARI $= 0.741$, an upper bound on what any estimator can achieve in this design because the two classes overlap.

The full HTML report is `MLCCUB_Results_Simulation_Final.html` (or produced by knitting the `.Rmd`).

---

## Data

The analysis uses the built-in `univer` dataset from the [`CUB`](https://cran.r-project.org/package=CUB) package (Iannario, M., Piccolo, D.). No external data download is needed.

---

## Reproducibility notes

- `set.seed(123)` is set globally; the oracle ARI uses `set.seed(2026)` and the simulation loop uses per-task seeds derived from `1000 + i`, so the results do not depend on the number of cores.
- The parallel backend uses `min(10, detectCores() - 1)` workers via `parallel::makeCluster()`. On a single-core machine the code falls back to `lapply()` automatically.
- In `CUBClustR` 1.0.0 the parallel mode of `check_identifiability()` (`n_cores > 1`) did not work in our tests; the report catches the error and repeats the computation with a single core.
- Simulation settings: $K \in \{1,2,3,4\}$ fitted per dataset, 5 EM starts per fit, and noise = 10 % of respondents replaced by a discretised Gaussian (standard deviation 1.5).
- Simulation results are cached in `results/sim_results.rds`, keyed by the simulation configuration. Delete the file (or set `USE_CACHE <- FALSE` inside the `.Rmd`) to force a fresh run.
- Exact package versions can be pinned with [`renv`](https://rstudio.github.io/renv/):
  ```r
  renv::init()
  renv::snapshot()   # writes renv.lock
  ```

---

## Citation

If you use this code, please cite the underlying methodology:

> Ventura, M., Jacques, J., & Zuccolotto, P. (2025). Model-based clustering of multivariate rating data accounting for feeling and uncertainty. *Journal of Classification*. https://doi.org/10.1007/s00357-025-09521-6

and the software it relies on:

```bibtex
@manual{CUBClustR,
  title  = {CUBClustR: Clustering Rating Data within the CUB Framework},
  author = {Ventura, M.},
  note   = {R package version 1.0.0}
}
```

---

## License

See the `LICENSE` file.

---


# =============================================================================
# install.R
# =============================================================================

# install.R -- installs every package listed in requirements.txt
# Usage: Rscript install.R

pkgs <- readLines("requirements.txt")
pkgs <- trimws(sub("#.*$", "", pkgs))
pkgs <- pkgs[nzchar(pkgs)]

is_local <- grepl("^CUBClustR", pkgs)
cran     <- pkgs[!is_local]
local    <- sub("^CUBClustR==?", "", pkgs[is_local])

# strip version pins, keep package names only
cran <- sub("^([A-Za-z0-9._]+).*", "\\1", cran)

installed   <- rownames(installed.packages())
to_install  <- setdiff(cran, installed)
if (length(to_install))
  install.packages(to_install, repos = "https://cloud.r-project.org")

if (length(local) && !"CUBClustR" %in% installed.packages()[, "Package"]) {
  tb <- list.files(pattern = "^CUBClustR_.*\\.tar\\.gz$", full.names = TRUE)
  if (!length(tb)) stop("Place CUBClustR_*.tar.gz next to install.R")
  install.packages(tb[1], repos = NULL, type = "source")
}

cat("\nAll required packages are installed.\n")