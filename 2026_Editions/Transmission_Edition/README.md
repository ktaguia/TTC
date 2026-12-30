# Transmission Edition

## Overview
This edition studies how monetary policy moves through financial conditions and into economic activity. It focuses on the links between policy rates, bank lending rates, credit growth, and downstream indicators such as consumption, investment, or employment.

## Analysis
The setup notebook captures the conventions of the other editions and verifies the local folder and Conda environment. Use a consistent time frequency when comparing the transmission stages. Correlations and lagged relationships are descriptive and do not establish causal effects.

## Environment
Create the Conda environment with `conda env create -f environment.yml`.

## Usage
1. Activate the environment: `conda activate transmission_edition`
2. Launch Jupyter: `jupyter notebook analysis.ipynb`
3. Run the setup and validation cells as needed.

## Data
Place local time-series CSV files in `data/`. See [data/README.md](data/README.md) for suggested fields and sources.