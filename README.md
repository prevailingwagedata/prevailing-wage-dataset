# Prevailing Wage Packages by County: California and Washington (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24856829.svg)](https://doi.org/10.5281/zenodo.24856829)

A county-level dataset of prevailing wage rates for six construction trades in California and Washington, built only from the official state determinations. It is the dataset behind the [Prevailing Wage Report 2026](https://prevailingwagedata.com/reports/prevailing-wage-report-2026).

- **Rows:** 547 county × trade rates
- **Coverage:** 57 California counties and 39 Washington counties
- **Trades:** inside electrician, plumber/pipefitter, sheet metal worker, roofer, glazier, bricklayer/brick mason
- **Unit:** US dollars per hour, straight time
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Publisher:** Prevailing Wage Data (https://prevailingwagedata.com)
- **Also on:** [Zenodo](https://doi.org/10.5281/zenodo.24856829) · [Kaggle](https://www.kaggle.com/datasets/prevailingwagedata/prevailing-wage-rates-by-county-ca-and-wa-2026)

## Files

| File | Description |
|---|---|
| `prevailing-wage-packages-ca-wa-2026.csv` | The dataset (UTF-8, comma-separated, header row) |
| `datapackage.json` | Machine-readable schema ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) |
| `CITATION.cff` | Citation metadata |

## Columns

| Column | Type | Description |
|---|---|---|
| `state` | string | `CA` or `WA` |
| `county` | string | County name |
| `trade` | string | Trade, using the main (standard) classification |
| `basic_hourly_rate` | number | Basic hourly wage, USD |
| `fringe` | number | Employer fringe payments per hour (health & welfare, pension, vacation/holiday, training and other payments), USD |
| `total_hourly_package` | number | `basic_hourly_rate + fringe`, USD |
| `rate_issued_or_effective` | date (ISO 8601) | California: issue date of the determination. Washington: effective date of the rate |

## Sources

- **California:** Department of Industrial Relations (DIR), General Prevailing Wage Determinations, period 2026-2. https://www.dir.ca.gov/OPRL/2026-2/PWD/index.htm
- **Washington:** Department of Labor & Industries (L&I), journey-level prevailing wage rates (most rates effective 2026-09-02). https://secure.lni.wa.gov/wagelookup/rates/journey-level-rates

Data retrieved in November 2026.

## Methodology

1. **One rate per county and trade.** Each row is the rate for the main classification of the trade, not specialty classifications (for example, inside wireman rather than cable splicer or tunnel work).
2. **California:** where a county has more than one matching rate for the classification (for example, different area agreements), the row reports the highest total package. Rates with a total at or below the basic rate, or a basic rate below the state minimum wage, are excluded.
3. **Washington:** the row reports the median of the journey-level rates for the trade in the county. Tunnel variants are excluded.
4. **Totals** are recomputed as basic rate plus fringe, rounded to cents.
5. **Dates.** A small number of California rows carry determinations issued before 2025 because DIR has not reissued them. They are kept and dated so users can filter them out.

## Limitations

- Prevailing wages change through the year. Always confirm the applicable rate with DIR or L&I for the bid advertisement date of a specific project.
- Apprentice rates, overtime rates and travel/subsistence provisions are not included.
- This dataset is not legal advice and is not an official government publication.

## Citation

> Prevailing Wage Data (2026). *Prevailing Wage Packages by County: California and Washington (2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24856829

## Updates and contact

The dataset is updated when the states publish new determinations. Current county rates for all crafts are at https://prevailingwagedata.com.

Questions or corrections: contact@prevailingwagedata.com
