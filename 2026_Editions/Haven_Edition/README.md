# 60/40 Edition - Newsletter Analysis

## Overview
This analysis examines the relationship between equities and bonds in a 60/40 portfolio, including diversification, returns, and risk dynamics.

## Key Insights
(To be filled based on specific analysis)

## Data Sources
- Yahoo Finance: adjusted-close SPY total-return proxy for Chart 1 from 1995 and adjusted-close SPY/IEF proxies for Chart 2 from 2003.
- FRED `DGS10`: 10-year Treasury constant-maturity yield used to estimate the Chart 1 daily-rolled 10-year par Treasury return.
- FRED `THREEFYTP10`: Federal Reserve Board Kim-Wright 10-year zero-coupon term-premium estimate.

## Methodology
The analysis uses adjusted prices, which incorporate ETF distributions. Chart 1 pairs SPY with a transparent, daily-rolled 10-year par-bond estimate derived from FRED `DGS10`. Chart 2 uses SPY and IEF as a public 60/40 proxy from 2003 onward. These are not substitutes for the licensed S&P 500 Total Return, S&P U.S. Treasury Current 10-Year, or Bloomberg U.S. Aggregate indices. Chart 2 uses the live FRED Kim-Wright series as a public term-premium proxy; it is not the NY Fed ACM model.

## Charts Generated
(To be updated with specific charts and visualizations)

## Requirements
- pandas-datareader
- fredapi
- Standard data science stack (pandas, numpy, matplotlib, seaborn)

## Environment Setup
```bash
conda env create -f environment.yml
conda activate sixty_forty_edition
```