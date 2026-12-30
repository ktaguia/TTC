# Data

## Chart 1 data

The notebook fetches daily indicative 10-year USD SOFR OIS par-rate estimates from the [CheckMySwap archive](https://www.checkmyswap.com/rates), starting March 19, 2026. These estimates are based on DTCC transaction reports and are not ICE benchmark rates. The notebook matches them by date to FRED `DGS10`, without filling missing dates, and retains the reported method and trade counts in `swap_observations`.

CheckMySwap indicates that dated snapshots may be revised and that older methodology may differ. Confirm permission with the provider before republishing its data or derived charts.

CheckMySwap's [pricing-library conventions](https://github.com/opensource-pricers/irs#conventions) specify annual ACT/360 for USD SOFR, but the archive does not confirm the convention of every underlying trade. Treasury [CMT yields](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/interest-rates-frequently-asked-questions) use actual-day counts and semiannual bond-equivalent quotation. The notebook subtracts the published rates without normalizing these conventions.

The notebook also downloads FRED `DGS10`, `SOFR`, and `IORB`, and NY Fed `PDPOSGST-TOT`. No local swap-rate CSV or credentials are required.
