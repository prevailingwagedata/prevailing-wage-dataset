# Prevailing Wage Packages by County: California, Washington and New York (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24856829.svg)](https://doi.org/10.5281/zenodo.24856829)

A county-level dataset of prevailing wage rates for six construction trades in California, Washington and New York, built only from the official state determinations. Version 2.0 added New York State (NYSDOL Article 8 schedules, 2026-2027); version 2.1 completes California and corrects the New York coverage (see Changes). The California and Washington rows are the dataset behind the [Prevailing Wage Report 2026](https://prevailingwagedata.com/reports/prevailing-wage-report-2026).

- **Rows:** 807 county × trade rates (553 CA/WA + 254 NY)
- **Coverage:** 58 California counties, 39 Washington counties and 57 New York counties (the five New York City boroughs are not included, see Methodology). Not every county has a row for every trade.
- **Trades:** inside electrician, plumber/pipefitter, sheet metal worker, roofer, glazier, bricklayer/brick mason
- **Unit:** US dollars per hour, straight time
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Publisher:** Prevailing Wage Data (https://prevailingwagedata.com)
- **Also on:** [Zenodo](https://doi.org/10.5281/zenodo.24856829) · [Kaggle](https://www.kaggle.com/datasets/prevailingwagedata/prevailing-wage-rates-by-county-ca-and-wa-2026) · [Hugging Face](https://huggingface.co/datasets/prevailingwagedata/prevailing-wage-rates-by-county)

## Files

| File | Description |
|---|---|
| `prevailing-wage-packages-2026.csv` | The dataset, all three states (UTF-8, comma-separated, header row) |
| `prevailing-wage-packages-ca-wa-2026.csv` | Version 1.0 file (California and Washington only), kept unchanged for existing citations |
| `datapackage.json` | Machine-readable schema ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) |
| `CITATION.cff` | Citation metadata |

## Columns

| Column | Type | Description |
|---|---|---|
| `state` | string | `CA`, `WA` or `NY` |
| `county` | string | County name |
| `trade` | string | Trade, using the main (standard) classification |
| `basic_hourly_rate` | number | Basic hourly wage, USD |
| `fringe` | number | Employer fringe payments per hour (health & welfare, pension, vacation/holiday, training and other payments; New York: supplemental benefits), USD |
| `total_hourly_package` | number | `basic_hourly_rate + fringe`, USD |
| `rate_issued_or_effective` | date (ISO 8601) | California: issue date of the determination. Washington and New York: effective date of the rate |

## Sources

- **California:** Department of Industrial Relations (DIR), General Prevailing Wage Determinations, period 2026-2. https://www.dir.ca.gov/OPRL/2026-2/PWD/index.htm
- **Washington:** Department of Labor & Industries (L&I), journey-level prevailing wage rates (most rates effective 2026-09-02). https://secure.lni.wa.gov/wagelookup/rates/journey-level-rates

- **New York:** Department of Labor (NYSDOL), Bureau of Public Work, Article 8 prevailing wage schedules for 2026-07-01 to 2027-06-30, last published 2026-12-01. https://apps.labor.ny.gov/wpp/publicViewPWChanges.do

California data retrieved on 8 December 2026; Washington and New York data on 15 December 2026.

## Methodology

1. **One rate per county and trade.** Each row is the rate for the main classification of the trade, not specialty classifications (for example, inside wireman rather than cable splicer or tunnel work).
2. **California:** where a county has more than one matching rate for the classification (for example, different area agreements), the row reports the highest total package. Rates with a total at or below the basic rate, or a basic rate below the state minimum wage, are excluded.
3. **Washington:** the row reports the median of the journey-level rates for the trade in the county. Tunnel variants are excluded.
4. **Totals** are recomputed as basic rate plus fringe, rounded to cents.
5. **New York:** the row reports the main classification of the trade's standard county schedule. Supplements expressed partly as a percentage of the wage (for example "$32.85 + 3% of wage") or split into two amounts are added up. Counties where NYSDOL publishes several schedules under the same trade name (common in the New York City area), and rates whose supplements use a formula that cannot be computed reliably, are left out rather than guessed. The five New York City boroughs (Bronx, Kings, New York, Queens, Richmond) are left out for this reason.
6. **Dates.** A small number of California rows carry determinations issued before 2025 because DIR has not reissued them. They are kept and dated so users can filter them out.

## Limitations

- Prevailing wages change through the year. Always confirm the applicable rate with DIR, L&I or NYSDOL for a specific project (in New York, the contracting agency obtains the official schedule from the Bureau of Public Work).
- Scheduled (predetermined) increases are not applied: each row shows the rate in force on the date in `rate_issued_or_effective`. Several determinations carry increases dated later, for example on 1 January 2027; see https://prevailingwagedata.com/upcoming-increases/ .
- Apprentice rates, overtime rates and travel/subsistence provisions are not included.
- This dataset is not legal advice and is not an official government publication.

## Changes

**2.1.0 (2026-12-17)**
- Added Contra Costa County, California (6 rows), which was missing from 2.0.0.
- Removed 2 New York rows (Herkimer and Oneida, plumber/pipefitter): their benefit is a formula that cannot be computed reliably, so they now follow the rule in Methodology (left out rather than guessed).
- Corrected the New York coverage statement: the rows cover 57 counties, not 62 (the five New York City boroughs were never included).
- The other 547 California and Washington rows are identical to 2.0.0. The remaining 254 New York rows were checked against the NYSDOL data retrieved on 15 December 2026 (schedules published 2026-12-01).

**2.0.0 (2026-12-05)**
- Added New York State.

## Citation

> Prevailing Wage Data (2026). *Prevailing Wage Packages by County: California, Washington and New York (2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24856829

## Updates and contact

The dataset is updated when the states publish new determinations. Current county rates for all crafts are at https://prevailingwagedata.com.

Questions or corrections: contact@prevailingwagedata.com
