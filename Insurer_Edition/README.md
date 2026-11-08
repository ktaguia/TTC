# Insurer Edition

## Overview

The analysis compares life insurer financial assets with a corporate credit
spread, and the 36-month rolling correlation between changes in Treasury yield
volatility and corporate spreads. It uses publicly available proxies where the
requested ICE data are not available over the full period. Neither chart
establishes that insurance demand causes changes in credit pricing.

## Data Sources

- [Federal Reserve Z.1, life insurance companies' total financial assets](https://fred.stlouisfed.org/series/BOGZ1FL544090005Q):
  quarterly end-of-period levels, millions of dollars, converted to trillions.
- [Federal Reserve Gilchrist-Zakrajsek (GZ) corporate credit spread](https://www.federalreserve.gov/econres/notes/feds-notes/updating-the-recession-risk-and-the-excess-bond-premium-20161006.html):
  monthly spread in percentage points, converted to basis points. The GZ
  sample covers US nonfinancial corporate issuers, including below-investment-grade
  issuers; it is **not** an investment-grade option-adjusted spread.
- [10-year Treasury constant maturity yield (DGS10)](https://fred.stlouisfed.org/series/DGS10):
  daily yield in percent. Monthly realized volatility is the sample standard
  deviation of daily changes in basis points, annualized by the square root of
  252. This is backward-looking and represents one maturity, **not** the
  forward-looking, multi-maturity ICE BofA MOVE index.

The [ICE investment-grade OAS on FRED](https://fred.stlouisfed.org/series/BAMLC0A0CM)
is limited to three years of observations as of April 2026; its source terms
also restrict redistribution. The proxies avoid splicing incompatible historical
series and make the full historical correlation reproducible without Bloomberg.

Chart 1 uses quarter-end asset values and monthly GZ spreads from 2015, without
interpolating assets. Its annotations compare Q3 2022 with the latest quarter
for which both series are available. Chart 2 correlates month-to-month **level changes** in
realized volatility and the GZ spread over 36 consecutive months, plotting
from 2016. Monthly volatility requires at least 15 daily yield changes and a
completed calendar month; missing months are not forward-filled. The earliest
correlation uses prior history to fill the first window. The chart ends at the latest month common to both inputs
with a complete window. The data are revised and released on different
schedules; observation dates, not release dates, are shown, so this is not a
point-in-time backtest. The notebook prints latest dates and values rather than
relying on placeholder claims.

## Environment
Run `conda env create -f environment.yml` to set up the analysis environment.

## Usage
1. Activate the environment: `conda activate insurer_edition`
2. Register its Jupyter kernel if needed:
   `python -m ipykernel install --user --name insurer_edition --display-name "Python (insurer_edition)"`
3. Launch Jupyter: `jupyter notebook credit_analysis.ipynb`
4. Run all cells. Internet access is required. The analysis code is contained
   in the notebook, and the charts are written to `data/`.
   The existing `analysis.ipynb` remains the environment setup scaffold.
