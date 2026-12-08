# Age of onset and longitudinal trajectories of MRI-based brain arteriolosclerosis

This repository contains the R code supporting the manuscript:

> **Age of Onset and Longitudinal Trajectories of MRI-Based Brain Arteriolosclerosis in Older Adults**

The code reproduces the Gaussian mixture model threshold, sex and race/ethnicity models for estimated high-ARTS onset age, neuropathologic associations, and longitudinal mixed-effects models reported in the manuscript.

---

## Data availability

Individual-level data are not included in this repository. Data can be requested for research purposes through the Rush Alzheimer’s Disease Center Research Resource Sharing Hub (https://www.radc.rush.edu/), subject to institutional approval and a data-use agreement.

The MATLAB code used to estimate high-ARTS onset age with Sampled Iterative Local Approximation (SILA) is available at https://github.com/Betthauser-Neuro-Lab/SILA-AD-Biomarker.

---

## Repository structure

- `analysis/arts_score_paper.Rmd` — manuscript analyses, tables, and figures.
- `data/` — local input files. See `data/README.md`. This folder is not uploaded.
- `figures/` — figures written when the notebook is run.

---

## Software

- R
- Packages: `dplyr`, `tidyverse`, `ggplot2`, `ggeffects`, `tableone`, `kableExtra`, `mclust`, `gridExtra`, `sjPlot`, `lme4`, `lmerTest`, `patchwork`, `ggpubr`, `ggstatsplot`, `MatchIt`

---

## How to run

1. Place the three CSV files named in `data/README.md` in `data/`.
2. Set the working directory to `analysis/`, or to the repository root.
3. Knit `analysis/arts_score_paper.Rmd`.

---

## Citation

If you use this code, please cite the associated manuscript.
