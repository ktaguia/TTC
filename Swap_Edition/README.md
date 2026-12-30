# Swap Edition

## Overview
Examines the post-LIBOR U.S. 10-year SOFR swap spread alongside primary-dealer net Treasury positions, with SOFR minus IORB as an overnight funding-context chart.

Chart 1 starts March 19, 2026, the beginning of the available CheckMySwap USD archive. Chart 2 starts July 3, 2023. The charts are descriptive and do not establish that dealer balance-sheet constraints caused swap-spread inversion.

## Data Sources
- FRED: `DGS10`, `SOFR`, and `IORB`.
- Federal Reserve Bank of New York: Primary Dealer Statistics series `PDPOSGST-TOT`.
- CheckMySwap: indicative 10-year USD SOFR OIS rates estimated from DTCC transaction reports. See [`data/README.md`](data/README.md).

## Environment
Run `conda env create -f environment.yml` to set up the analysis environment.

## Usage
1. Activate the environment: `conda activate swap_edition`
2. Launch Jupyter from this directory: `jupyter notebook analysis.ipynb`
3. Run cells from top to bottom. The notebook downloads public-source data; Chart 1 requests the available dated swap-rate snapshots and does not require a Bloomberg export.
