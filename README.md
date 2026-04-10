# Allen Brain Observatory Receptive Field Analysis

This repository contains two Google Colab / Jupyter notebooks for analyzing receptive field selectivity metrics from the Allen Brain Observatory Visual Coding dataset.

## Notebooks

- `VISp_receptive_field.ipynb`  
  Compares receptive field properties across four cell types in primary visual cortex (VISp):
  - L2/3 pyramidal-like neurons (`Cux2-CreERT2`)
  - VIP neurons (`Vip-IRES-Cre`)
  - Sst neurons (`Sst-IRES-Cre`)
  - Pvalb neurons (`Pvalb-IRES-Cre`)

- `L23_Pyramidal_Neurons_receptive_field.ipynb`  
  Compares receptive field properties of L2/3 pyramidal neurons across visual cortical areas:
  - VISp
  - VISal
  - VISam
  - VISl
  - VISpm
  - VISrl

## Input data

These notebooks require the file:

- `cell_metrics_jc.csv`

This file should be obtained from the **Allen Brain Observatory Viewer** / Visual Coding dataset and is not included in this repository by default.
*The downloaded query data might be named differently; please change accordingly!*
Place the file locally or upload it into Colab before running the notebooks.

## Metrics analyzed

The notebooks analyze the following receptive field-related metrics:

- `osi_sg` = static grating orientation selectivity index
- `dsi_dg` = drifting grating direction selectivity index
- `image_sel_ns` = natural scenes image selectivity index

## Analyses performed

For each comparison, the notebooks:
1. Filter the relevant subset of cells
2. Extract the requested selectivity metric
3. Perform one-way ANOVA
4. Perform Tukey HSD / Tukey-Kramer post hoc testing
5. Generate violin + box plots of the metric distribution

## Requirements

Typical Python packages used:
- pandas
- scipy
- matplotlib
- statsmodels
- numpy

## Notes

Because the raw CSV file may be large, this repository focuses on the analysis notebooks, processed outputs, and figures rather than redistributing the full source dataset.

## Author

Kimhun Tuntikawinwong
