# Input files

Do not commit these files. Request the individual-level data through the Rush Alzheimer’s Disease Center Research Resource Sharing Hub (https://www.radc.rush.edu/).

Place the following files in this folder before running `analysis/arts_score_paper.Rmd`:

- `mri_arts_long.csv` — longitudinal MRI and ARTS file, one row per scan, including demographics, age at death, and neuropathologic measures.
- `SILA_estimate_arts_mguc_translation_20241003.csv` — person-level SILA estimated high-ARTS onset age.
- `SILA_arts_curve_mguc_translation_20241003.csv` — SILA group curve.

The SILA estimates were produced with the MATLAB code at https://github.com/Betthauser-Neuro-Lab/SILA-AD-Biomarker.
