# Transmission Edition Data Directory

## Overview
Store local observations used to trace monetary policy transmission from policy settings through borrowing conditions to economic activity.

## Notebook Inputs
Chart 1 downloads EUR/USD (`EXUSEU`) and U.S. Treasury yields (`DGS2`, `DGS10`) from FRED using `pandas_datareader`, the euro-area 2-year spot yield from the ECB Data Portal, and the 10-year ACM term premium (`ACMTP10`) directly from the NY Fed workbook. The NY Fed ACM model is U.S.-only, so this is a U.S. term-premium proxy, not a U.S.-euro-area premium differential.

Chart 2 fetches monthly broad real effective exchange-rate indices from BIS and primary-balance observations (`GGXONLB_NGDP`) from the IMF April 2026 WEO workbook. The notebook caches normalized source extracts as `bis_reer_g10.csv` and `imf_primary_balance_g10.csv`. IMF values later than each country's `LATEST_ACTUAL_ANNUAL_DATA` are labeled projections. The chart reverses the balance sign so positive values mean deficits; projected values must not be described as realized outcomes.

The notebook exports `chart1_fx_term_premium_rolling_corr.png` and `chart2_g10_reer_vs_primary_deficits.png` here when the analysis runs.

## Sources
- FRED: [EXUSEU](https://fred.stlouisfed.org/series/EXUSEU), [DGS2](https://fred.stlouisfed.org/series/DGS2), [DGS10](https://fred.stlouisfed.org/series/DGS10)
- ECB Data Portal: [Euro area yield curves](https://data.ecb.europa.eu/data/datasets/YC)
- New York Fed: [Treasury term-premium estimates](https://www.newyorkfed.org/research/data_indicators/term-premia)
- BIS: [Effective exchange rates](https://data.bis.org/topics/EER)
- IMF: [World Economic Outlook database](https://data.imf.org/en/datasets/IMF.RES:WEO)

The notebook does not invent fallback observations. Source extracts are refreshed from the providers at run time; generated PNGs and normalized CSVs are local outputs.