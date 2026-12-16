# Health multilateral disbursements dashboard

Interactive dashboard of disbursements from the **Global Fund**, **World Bank IDA (health sectors)** and **Gavi** to low and middle income countries since 2015, built from IATI data.

**Live dashboard:** [https://adriangh3orghe.github.io/LIC_aid/#income]

This repository also holds CGD's internal health aid database, which builds on this dashboard: 11 funders, three sources, and country context, with an internal views page. See [Health aid database (internal)](#health-aid-database-internal) below.

## What it shows

- **Health aid by data source (top of both tabs):** total health aid disbursements to each income group and country as recorded by IATI, the OECD Creditor Reporting System (CRS) and IHME's Development Assistance for Health (DAH) database, in the same constant US dollars, with WHO external health spending as an independent reference. The income-group tab scores how closely each source agrees with the others and with WHO, to identify the most reliable source for country and income-group comparisons, particularly for low-income countries.
- **By income group:** annual disbursements from each funder to low, lower-middle and upper-middle income countries.
- **By country:** disbursements to a selected country by funder, stacked by activity, with a table of activities linked to their IATI records, plus country context: population, economic indicators and health spending by source (government, private, external).

## Data sources

| Data | Source |
|---|---|
| Disbursements | IATI data via [d-portal](https://d-portal.org), values in US dollars at IMF exchange rates |
| Income groups | World Bank historical income classifications (OGHIST), latest year |
| Economy | IMF World Economic Outlook (GDP, growth, inflation, government finances) |
| Population and health spending | World Bank World Development Indicators, health spending from the WHO Global Health Expenditure Database |
| Health aid, all funders (comparison) | IATI via d-portal (all publishers); OECD CRS bulk file (`CRS.parquet`); IHME DAH database 1990–2026 |
| Price deflator (comparison) | US GDP deflator, IMF World Economic Outlook |

## Method notes

- Disbursements only (IATI transaction type 3), calendar years, from 2015.
- World Bank flows are limited to IDA (ODA flows, flow type 10) and to health sectors (OECD DAC codes 121, 122, 123, 130). Multi-sector projects count only their health share.
- d-portal splits multi-country transactions by recipient-country percentage.
- Countries keep their latest income classification for every year, not the classification at the time of disbursement.
- The most recent year is partial, and health spending data lag by two to three years.
- Data-source comparison: health means DAC sectors 121, 122, 123 and 130 (IATI and CRS) and IHME's total DAH. CRS counts ODA and private development finance, not other official flows; IHME leaves out channel-to-channel transfers (double counting) and IBRD. All values are converted to constant US dollars of IHME's price year (2023 in the 2026 release) with the US GDP deflator. Agreement is measured over the years all three sources cover with final data.

## Repository structure

```
iati_dportal.R       Download IATI disbursements from d-portal (no API key needed)
build_dashboard.R    Aggregate data, add country indicators, write docs/data.js
compare_sources.R    Compare total health aid in IATI, CRS and IHME, write docs/sources.js
lic_share_2023.R     Share of 2023 health aid going to low-income countries, by channel and source
refresh.R            Full update: clear cache, download, rebuild, push
docs/index.html      Dashboard page (served by GitHub Pages)
docs/data.js         Dashboard data (generated)
docs/sources.js      Data-source comparison (generated)
```

Scripts for the internal health aid database are listed under [Health aid database](#health-aid-database-internal) below.

Input files not stored in the repository: `OGHIST_*.xlsx` (World Bank) and `IMF_WEO_*.xlsx` (IMF), placed in the project folder; `CRS.parquet` (OECD) and `IHME_DAH (1990-2026).CSV` (IHME), in the project folder or your Downloads folder. Downloads are cached in `data/` (git-ignored).

## Updating

Every three to six months, in R from the project folder:

```r
source("refresh.R")
```

This takes one to two hours, mostly the d-portal download. Before running it, check for a newer OGHIST file (published each July) or WEO release (April and October), and update the file names at the top of the scripts. The WEO file is "WEO Entire Dataset in Excel" on the IMF's WEO dataset page (data.imf.org/datasets/WEO), not the Download Dataset button, which gives a different layout.

R packages: `arrow`, `httr2`, `readxl`, `countrycode`, `dplyr`, `purrr`, `readr`, `tidyr`, `jsonlite`, `WDI`, `gert`.


## Health aid database (internal)

A database of health aid from 11 funders (the Global Fund, Gavi, IDA (Health), WHO, UNICEF, UNAIDS, the United States, the United Kingdom, France, Australia, and Luxembourg) to each recipient country and year from 2015, drawn from IATI, the OECD CRS, and IHME, with country context alongside. It is the internal database for CGD's work on health aid to the poorest countries. The data dictionary, shared separately, defines every table and column and explains the known gaps and why the sources differ.

### Tables

All are written to `data/processed/` (git-ignored).

| File | One row per | Built by |
|---|---|---|
| `core_funder_country_year.csv` | source × funder × agency × recipient × year | `build_core_table.R` |
| `core_non_country_funder_year.csv` | source × funder × year, for money no source places in one country | `build_core_table.R` |
| `core_project_country_year.csv` | funder × IATI activity × recipient × year, for the Global Fund, Gavi, and IDA | `build_project_table.R` |
| `context_country_year.csv` | country × year, 2015–2030 | `build_context_table.R` |
| `wb_classification_panel.csv` | country × World Bank fiscal year, FY89–FY27 | `build_classification_panel.R` |
| `checks_report.md` | one line per check | `check_database.R` |

### Scripts

```
funder_crosswalk.R             Funders and agencies, with CRS donor and agency codes, IHME channels, and IATI publishers
build_classification_panel.R   World Bank income group, lending group, and fragile status by fiscal year
iati_funders.R                 IATI totals by funder, country, and sector from d-portal (cached in data/raw/iati_funders/)
iati_earmarked.R               The bilaterals' IATI money to the six multilaterals, taken out of their totals (cached in data/raw/iati_earmarked/)
build_deflator.R               US GDP deflator from the IMF WEO, for constant dollars (data/raw/us_gdp_deflator.csv)
compare_sources.R              All-donor comparison for Compare sources (docs/sources.js); run when rebuild_database.R says so
build_core_table.R             Core table from IATI, CRS, and IHME, with classifications at the time and today
build_project_table.R          Project table: IATI activities by country and year (Global Fund, Gavi, IDA)
build_context_table.R          Country context: World Bank indicators, IMF WEO, UN population, IMF debt ratings
build_views_data.R             Data file for the internal views page (docs/views_data.js)
check_database.R               Checks on every build, written to data/processed/checks_report.md
rebuild_database.R             Runs all of the above in order
docs/views.html                Internal views page: by income group, by funder, share over time, by country, compare sources
```

IDA comes from the transaction-level file written by `iati_dportal.R`. The US GDP deflator and the PPP factors both come from the IMF WEO (agreed with Adrian), from the same file.

### Input files

| File | Where | Used by |
|---|---|---|
| World Bank historical classification by income, lending, and fragile status (`.xlsx`) | project folder or Downloads | `build_classification_panel.R` |
| World Bank current classification (`.xlsx`), optional, for a cross-check | project folder or Downloads | `build_classification_panel.R` |
| `IMF_WEO_October 2026.xlsx` (IMF WEO, October 2026, all countries; the IMF's file is `WEOOct2026all.xlsx`) | project folder | `build_deflator.R`, `build_context_table.R`, `compare_sources.R` |
| `WPP_Total Population By Sex (2024).csv` (UN World Population Prospects 2024) | project folder | `build_context_table.R` |
| `IMF_DSA Ratings.csv`, built by hand from the IMF list of LIC DSAs as of 30 September 2026 | project folder (keep in the repository) | `build_context_table.R` |
| `IMF_DSA_Risk_Ratings_2015-2025.xlsx`, ratings from the IMF lists archived for 2015–2025 (one per year), checked against the PDFs | project folder (keep in the repository) | `build_context_table.R` |
| `IMF_MAC_SRDSF_Ratings.csv`, risk of sovereign stress for the 60 market-access countries, from the summary table of each country's latest IMF staff report (December 2026), checked against the PDFs | project folder (keep in the repository) | `build_context_table.R` |
| `CRS.parquet` (OECD CRS bulk file) | project folder or Downloads (not in the repository) | `build_core_table.R`, `check_database.R` |
| `IHME_DAH (1990-2026).CSV` (IHME DAH, September 2026 release; the main CSV from IHME's download) | project folder or Downloads (not in the repository) | `build_core_table.R`, `compare_sources.R` |

### Rebuilding

Before the first run, install the packages the scripts use:

```r
install.packages(c("dplyr", "readr", "tidyr", "purrr", "tibble", "readxl", "jsonlite",
                   "httr2", "curl", "countrycode", "arrow", "WDI"))
```

Then, in R, from the project folder (opening `LIC_aid.Rproj` in RStudio sets it):

```r
source("rebuild_database.R")
```

With cached downloads, this takes under a minute and doesn't publish anything. Settings at the top of the script force fresh downloads: `refresh_ida` (IDA transactions, slow), `refresh_iati_funders` (other funders' IATI totals), `refresh_iati_earmarked` (the bilaterals' money to the multilaterals, about an hour), and `refresh_wdi` (World Bank indicators). The script stops with a message naming the step if anything fails.

Then read the checks report:

```r
cat(readLines("data/processed/checks_report.md"), sep = "\n")
```

Each line starts with OK, NOTE, or CHECK. A CHECK is something new to look at: a missing file, a funder-year with no data beyond the known gaps, a context indicator with thin coverage, a funder-by-source total that has moved from the reference figures, or a Global Fund figure that no longer matches Policy Paper 371 or the February 2026 brief. When a deliberate change moves the totals, update the `reference` table in `check_database.R` and the data dictionary together.

### Views page

Open `docs/views.html` in a browser after a rebuild. It needs an internet connection for its chart library, fonts, flags, and globe. The page's settings are kept in its address, so a link opens the same view. It is published from a separate public repository, health-aid-views, at https://ainhoa-ph.github.io/health-aid-views/views.html, and `PUBLISHED_URL` near the end of the script holds that address so "Copy link to this view" gives a link others can open. After a rebuild, upload `docs/views.html` and `docs/views_data.js` there.

### Not stored in the repository

Large inputs and generated files stay out of git: `.gitignore` leaves out the downloaded inputs (World Bank, IMF WEO, CRS, IHME, and UN files), `data/`, logs, and `original/`. The ratings files built by hand (`IMF_DSA Ratings.csv`, `IMF_DSA_Risk_Ratings_2015-2025.xlsx`, and `IMF_MAC_SRDSF_Ratings.csv`) stay in the repository.
