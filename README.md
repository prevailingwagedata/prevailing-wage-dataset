# Prevailing Wage Packages by County in Seven US States (2026): CA, WA, NY, IL, MN, MO, OR

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24856829.svg)](https://doi.org/10.5281/zenodo.24856829)

A county-level dataset of prevailing wage rates for six construction trades in seven US states (California, Washington, New York, Illinois, Minnesota, Missouri and Oregon), built only from the official state publications. Version 3.0 adds Illinois, Minnesota, Missouri and Oregon; the 807 rows of version 2.1 are unchanged (see Changes). The California and Washington rows are the dataset behind the [Prevailing Wage Report 2026](https://prevailingwagedata.com/reports/prevailing-wage-report-2026).

- **Rows:** 2,403 county × trade rates (CA 319, WA 234, NY 254, IL 612, MN 522, MO 254, OR 208)
- **Coverage:** 58 California, 39 Washington, 57 New York (the five New York City boroughs are not included), 102 Illinois, 87 Minnesota, 77 Missouri (counties with surveyed rates, see Methodology) and 36 Oregon counties. Not every county has a row for every trade.
- **Trades:** inside electrician, plumber/pipefitter, sheet metal worker, roofer, glazier, bricklayer/brick mason
- **Unit:** US dollars per hour, straight time
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Publisher:** Prevailing Wage Data (https://prevailingwagedata.com)
- **Also on:** [Zenodo](https://doi.org/10.5281/zenodo.24856829) · [Kaggle](https://www.kaggle.com/datasets/prevailingwagedata/prevailing-wage-rates-by-county-ca-and-wa-2026) · [Hugging Face](https://huggingface.co/datasets/prevailingwagedata/prevailing-wage-rates-by-county)

## Files

| File | Description |
|---|---|
| `prevailing-wage-packages-2026.csv` | The dataset, all seven states (UTF-8, comma-separated, header row) |
| `prevailing-wage-packages-ca-wa-2026.csv` | Version 1.0 file (California and Washington only), kept unchanged for existing citations |
| `datapackage.json` | Machine-readable schema ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) |
| `CITATION.cff` | Citation metadata |

## Columns

| Column | Type | Description |
|---|---|---|
| `state` | string | `CA`, `WA`, `NY`, `IL`, `MN`, `MO` or `OR` |
| `county` | string | County name |
| `trade` | string | Trade, using the main (standard) classification |
| `basic_hourly_rate` | number | Basic hourly wage, USD. Blank for Missouri (see Methodology) |
| `fringe` | number | Employer fringe payments per hour (health & welfare, pension, vacation/holiday, training and other payments; New York: supplemental benefits), USD. Blank for Missouri |
| `total_hourly_package` | number | `basic_hourly_rate + fringe`, USD. Missouri: the published rate, which already includes fringe |
| `rate_issued_or_effective` | date (ISO 8601) | California: issue date of the determination. Illinois: date IDOL posted the county schedule. Washington, New York, Minnesota, Missouri and Oregon: effective date of the rate |

## Sources

- **California:** Department of Industrial Relations (DIR), General Prevailing Wage Determinations, period 2026-2. https://www.dir.ca.gov/OPRL/2026-2/PWD/index.htm
- **Washington:** Department of Labor & Industries (L&I), journey-level prevailing wage rates (most rates effective 2026-09-02). https://secure.lni.wa.gov/wagelookup/rates/journey-level-rates

- **New York:** Department of Labor (NYSDOL), Bureau of Public Work, Article 8 prevailing wage schedules for 2026-07-01 to 2027-06-30, last published 2026-12-01. https://apps.labor.ny.gov/wpp/publicViewPWChanges.do

- **Illinois:** Department of Labor (IDOL), prevailing wage rates by county, schedules posted 2026-12-15. https://labor.illinois.gov/laws-rules/conmed/current-prevailing-rates.html
- **Minnesota:** Department of Labor and Industry (DLI), commercial prevailing wage rates effective 2026-12-07. https://secure.doli.state.mn.us/prevwage/list.php?type=commercial
- **Missouri:** Department of Labor and Industrial Relations, Division of Labor Standards, Annual Wage Order No. 33 (in effect since 2026-05-29). https://laborwebapps.mo.gov/dls/prevailingwage
- **Oregon:** Bureau of Labor and Industries (BOLI), Prevailing Wage Rates for Public Works Contracts effective 2026-09-03, as amended 2026-10-05. https://www.oregon.gov/boli/employers/Pages/prevailing-wage-rates.aspx

California data retrieved on 8 December 2026; Washington and New York data on 15 December 2026; Illinois, Minnesota, Missouri and Oregon data on 19 December 2026.

## Methodology

1. **One rate per county and trade.** Each row is the rate for the main classification of the trade, not specialty classifications (for example, inside wireman rather than cable splicer or tunnel work).
2. **California:** where a county has more than one matching rate for the classification (for example, different area agreements), the row reports the highest total package. Rates with a total at or below the basic rate, or a basic rate below the state minimum wage, are excluded.
3. **Washington:** the row reports the median of the journey-level rates for the trade in the county. Tunnel variants are excluded.
4. **Totals** are recomputed as basic rate plus fringe, rounded to cents.
5. **New York:** the row reports the main classification of the trade's standard county schedule. Supplements expressed partly as a percentage of the wage (for example "$32.85 + 3% of wage") or split into two amounts are added up. Counties where NYSDOL publishes several schedules under the same trade name (common in the New York City area), and rates whose supplements use a formula that cannot be computed reliably, are left out rather than guessed. The five New York City boroughs (Bronx, Kings, New York, Queens, Richmond) are left out for this reason.
6. **Illinois:** the main classification of the trade (no specialty class) on the building or all-work schedule. Where IDOL splits a county into regions, the row reports the highest total package. A few counties share one schedule; each keeps its own row.
7. **Minnesota:** the county's commercial rate for the trade. Where DLI certified an adjacent county's rate for that county (marked with an asterisk on DLI's sheets), that is the rate that applies there and it is used.
8. **Missouri:** the building rate for the occupational title. Missouri publishes one hourly rate that already includes fringe benefits, so `basic_hourly_rate` and `fringe` are blank and `total_hourly_package` holds the published rate. Rates set at the public works contracting minimum wage (titles with fewer than 1,000 reported hours in the county) are left out, so Missouri has fewer rows per trade.
9. **Oregon:** BOLI prices the electrician, plumber, sheet metal worker and roofer by area (lists of counties); where a county falls in more than one area, the row reports the highest total package. Glazier and bricklayer have one statewide rate, repeated for every county.
10. **Dates.** A small number of California rows carry determinations issued before 2025 because DIR has not reissued them. They are kept and dated so users can filter them out.

## Limitations

- Prevailing wages change through the year. Always confirm the applicable rate with the state agency (DIR, L&I, NYSDOL, IDOL, DLI, Missouri DLS or BOLI) for a specific project (in New York, the contracting agency obtains the official schedule from the Bureau of Public Work).
- Scheduled (predetermined) increases are not applied: each row shows the rate in force on the date in `rate_issued_or_effective`. Several determinations carry increases dated later, for example on 1 January 2027; see https://prevailingwagedata.com/upcoming-increases/ .
- Apprentice rates, overtime rates and travel/subsistence provisions are not included.
- This dataset is not legal advice and is not an official government publication.

## Changes

**3.0.0 (2026-12-20)**
- Added Illinois (612 rows, 102 counties), Minnesota (522 rows, 87 counties), Missouri (254 rows, 77 counties) and Oregon (208 rows, 36 counties), with the method in Methodology 6–9.
- Missouri rows leave `basic_hourly_rate` and `fringe` blank (one published rate, fringe included).
- The 807 rows of 2.1.0 are unchanged. Every new row was checked against the county pages of prevailingwagedata.com built from the same official files.

**2.1.0 (2026-12-17)**
- Added Contra Costa County, California (6 rows), which was missing from 2.0.0.
- Removed 2 New York rows (Herkimer and Oneida, plumber/pipefitter): their benefit is a formula that cannot be computed reliably, so they now follow the rule in Methodology (left out rather than guessed).
- Corrected the New York coverage statement: the rows cover 57 counties, not 62 (the five New York City boroughs were never included).
- The other 547 California and Washington rows are identical to 2.0.0. The remaining 254 New York rows were checked against the NYSDOL data retrieved on 15 December 2026 (schedules published 2026-12-01).

**2.0.0 (2026-12-05)**
- Added New York State.

## Citation

> Prevailing Wage Data (2026). *Prevailing Wage Packages by County in Seven US States (2026): CA, WA, NY, IL, MN, MO, OR* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24856829

## Updates and contact

The dataset is updated when the states publish new determinations. Current county rates for all crafts are at https://prevailingwagedata.com.

Questions or corrections: contact@prevailingwagedata.com
