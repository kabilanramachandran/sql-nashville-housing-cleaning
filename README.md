# Nashville Housing Data Cleaning — SQL

> Summary first, workings after.

![Nashville Housing Data Cleaning — SQL dashboard](outputs/dashboard.png)

> MySQL data-cleaning pipeline turning raw Nashville housing records into a standardised, reporting-ready view.

## Business problem
Raw property data with NULL addresses, Y/N flags, and unstructured address fields cannot be reported on until it is cleaned and standardised.

## Method & tools
- MySQL: `nashville_data_cleaning.sql` — UPDATE/JOIN cleaning, CASE standardisation, address splitting (SUBSTRING_INDEX), NULL profiling, CREATE VIEW (`v_clean_nashville`)
- Step screenshots in `screenshots/`
- Dashboard visual above summarises the documented cleaning results

## Key results
| Result | Detail |
|---|---|
| SoldAsVacant standardised | Y/N → Yes/No across 30 records |
| Address split | PropertyAddress → Street + City |
| NULLs found | 1 address · 2 prices · 1 owner name |
| Clean view | `v_clean_nashville`, 28 verified records |
| Price trend | Avg $195K (2013) → $274K (2016), +40% |

## How to run
Load the housing dataset into MySQL as `nashville_housing` in a `PortfolioProject` schema, then run `nashville_data_cleaning.sql`.

## Skills shown
SQL data cleaning · standardisation · NULL handling · reporting view design

## Honest limitations
Raw dataset is not included in this repo (SQL + screenshots are), and the cleaned sample is small (28-record view). Figures are from the original documented query results.

## Work with me

I help finance teams and founders with FP&A, dashboards, and automation — the same approach shown in this project, applied to your data.

**Portfolio & services:** https://kabilanramachandran.github.io/

*Kabilan Ramachandran — Finance, AI & Digital Solutions · MSc Business Analysis · CIMA in progress (Management Case Study level)*
