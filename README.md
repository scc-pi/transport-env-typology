# Neighbourhood Transport Environment Typology

**Repo owner:** Laurie Platt  
**Status:** Initial development  

An unsupervised machine learning clustering project that groups Sheffield's 343 Lower Super Output Areas (LSOAs) into transport environment types using publicly available data.

The resulting typology, the **Neighbourhood Transport Environment Typology (NTET)**, provides a common evidence base for transport planning, regeneration, climate policy, and public health interventions across the city.

## Methodology

The project follows five stages:

1. **Data preparation** - extract, process, and assemble a neighbourhood-level analytical dataset.  
2. **Exploratory analysis** - feature scaling, correlation analysis, and understanding principal dimensions of variation (e.g. urban intensity, car dependency, accessibility).  
3. **Clustering** - compare K-Means, Hierarchical Clustering, and Gaussian Mixture Models.  
4. **Evaluation** - assess cluster robustness via silhouette score, stability, statistical separation, and policy interpretability.  
5. **Communicate** - the results.  

## Running the Pipeline

The pipeline has two main steps:

1. ETL  
2. EDA & Clustering

### 1. ETL

The ETL part of the pipeline is managed with [`{targets}`](https://books.ropensci.org/targets/).  

```r
# Run the full pipeline (from the R console)
targets::tar_make() 
```

The ETL pipeline includes OS data that requires an API key. This is acquired via an [OS Data Hub API project](https://docs.os.uk/os-apis/core-concepts/getting-started-with-an-api-project). The pipeline assumes a variable called `OS_API_KEY` has been set in the `.Renviron` file.    

```r
# To set the OS API key (from the R console)
# replace 2nd argument with actual API key
usethis::use_env_var("OS_API_KEY", "123456789ABCDEFGHIJ") 
```

Key ETL pipeline targets include:

| Target | Description |
|--------|-------------|
| `sf_lsoa` | Sheffield LSOA boundaries (sf object) |
| `df_lsoa_road_network` | Road density, A-road share and junction density per LSOA |
| `df_lsoa_speed` | Speed limit profile and AM-peak average speed per LSOA |
| `df_lsoa_cycling` | Cycle infrastructure length and density per LSOA |
| `df_lsoa_traffic` | Mean AADF (all vehicles, cars, buses, cycles) per LSOA |
| `df_lsoa_bus_stops` | Bus stop count and density per LSOA |
| `df_lsoa_city_centre_dist` | Straight-line distance to Sheffield city centre per LSOA |
| `sf_lsoa_imd` | IMD 2025 rank and decile per LSOA |
| `df_lsoa_population` | Population density per LSOA (Census 2021) |
| `df_lsoa_cars` | Car/van availability per LSOA (Census 2021) |
| `df_lsoa_economic_activity` | Unemployment rate per LSOA (Census 2021) |
| `df_lsoa` | Assembled data frame of all candidate variables |

### 2. EDA & Clustering  

For the EDA & Clustering part of the pipeline we've adopted a Literate Programming approach using [Quarto](https://quarto.org/), rather than the Functional Programming approach of `{targets}`. The two don't have to be mutually exclusive, but we've kept them separate whilst the project is in development and at the proof-of-concept stage. The transparency, narrative, and exploratory characteristics of Literate Programming best suits our current EDA and clustering efforts.  

The rendering of Quarto documents is undertaken locally rather than via [GitHub Actions](https://docs.github.com/en/actions). 

```r
# Render all Quarto documents (from the terminal)
quarto render
```

[GitHub Pages](https://docs.github.com/en/pages) publish the rendered HTML files from the `docs/` repo directory on the `main` branch.  

## Project Structure

```
.
├── R/
│   └── ingest.R       # Functions to acquire raw data (API calls and file paths)
│   └── process.R      # Functions to aggregate each source to LSOA level
│   └── assemble.R     # Functions to assemble indicators to a single data frame
│   └── viz.R          # Functions to help with visualisations
├── _targets.R         # Targets pipeline definition
├── one-page.qmd       # Summary of what & why? (Quarto to HTML & .docx)
├── proposal.qmd       # Project proposal, includes how? (Quarto to HTML)
├── oac.qmd            # Exploration of Output Area Classifications (Quarto to HTML)
├── data.qmd           # Data preparation report (Quarto to HTML)
├── features.qmd       # Feature engineering report (Quarto to HTML)
├── data/
    ├── raw/           # API-sourced raw data files
├── _freeze/           # Enables Quarto website local execution with CI rendering  
├── docs/              # Output from `quarto render` e.g. proposal.html   
├── _quarto.yml        # Defines project level `quarto render` options e.g. `freeze: auto`
├── resources/         # Files used by the Quarto documents e.g. style.css
├── output/            # File output shared by the Quarto documents e.g. ons_oas_sheffield.xlsx 
```

The `data/` and `_targets/` directories are excluded from version control.

## Data

| Source (& license) | Description | Access |
|--------|-------------|--------|
| [OS NGD](https://www.ordnancesurvey.co.uk/products/os-ngd-api-features) <br/><span style="font-size: 80%">Contains OS data © Crown copyright and database right 2026. Available to public sector organisations via the [Public Sector Geospatial Agreement (PSGA)](https://www.ordnancesurvey.co.uk/customers/public-sector/public-sector-geospatial-agreement). Not redistributable.</span>| Road network (links, nodes), speed limits, average speeds, cycle/highway dedication | API (Data Package ID: 22969) |
| [DfT Road Traffic Statistics API](https://roadtraffic.dft.gov.uk/api) <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)</span>| Average Annual Daily Flow (AADF) per count point | API (Sheffield LA ID: 159) |
| [NaPTAN](https://www.data.gov.uk/dataset/naptan)  <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)</span>| Bus stop locations (ATCO area 370 — South Yorkshire) | API |
| [IMD 2025](https://www.gov.uk/government/statistics/english-indices-of-deprivation-2025)  <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)</span>| Index of Multiple Deprivation scores, ranks and deciles | API |
| [Census 2021 (NOMIS)](https://www.nomisweb.co.uk/sources/census_2021_bulk)  <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) — Contains National Statistics data © Crown copyright and database right 2026</span>| Population density (TS006), car availability (TS045), economic activity (TS066), industry (TS060) | API |
| [ONS Open Geography Portal](https://geoportal.statistics.gov.uk) <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) — Contains National Statistics data © Crown copyright and database right 2026</span>| 2021 LSOA boundaries for Sheffield | API |
| [GeoDS OAC 2021/2](https://data.geods.ac.uk/dataset/lsoac) <br/><span style="font-size: 80%">[Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)</span>| 2021/22 LSOA classifications | API |
| [SCC AGOL](https://sheffieldcc.maps.arcgis.com) | Sheffield City boundary | API |

Raw data files are excluded from this repository.

> OS NGD data is accessed under Sheffield City Council's PSGA membership. It may not be shared or redistributed outside of PSGA-permitted use. If you are reproducing or adapting this project, you will need your own PSGA membership or OS licence to access the NGD source files.

## Requirements

**R packages:**

```r
install.packages(c(
  "targets", "tarchetypes",
  "tidyverse", "sf", "here",
  "httr", "jsonlite",
  "gt", "gtExtras", "readxl",
  "leaflet", "osdatahub", "tidymodels",
  "tidyclust", "skimr", "usethis",
  "ggcorrplot", "factoextra", "hopkins",
  "writexl", "usethis"
))
```

**Session Info:**  

```
─ Session info ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 setting  value
 version  R version 4.6.1 (2026-06-24)
 os       Ubuntu 24.04.5 LTS
 system   x86_64, linux-gnu
 ui       Positron
 language (EN)
 collate  C.UTF-8
 ctype    C.UTF-8
 tz       UTC
 date     2026-12-02
 pandoc   NA
 quarto   1.8.27 @ /opt/quarto/bin/quarto

─ Packages ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 package      * version    date (UTC) lib source
 backports      1.5.1      2026-04-03 [1] RSPM (R 4.6.0)
 base64url      1.4        2018-05-14 [1] RSPM (R 4.6.0)
 broom        * 1.0.13     2026-05-14 [1] RSPM (R 4.6.0)
 callr          3.8.0      2026-06-05 [1] RSPM (R 4.6.0)
 class          7.3-23     2025-01-01 [2] CRAN (R 4.6.1)
 classInt       0.4-11     2025-01-08 [1] RSPM (R 4.6.0)
 cli            3.6.6      2026-04-09 [1] RSPM (R 4.6.0)
 codetools      0.2-20     2024-03-31 [2] CRAN (R 4.6.1)
 crosstalk      1.2.2      2025-08-26 [1] RSPM (R 4.6.0)
 data.table     1.18.6.1   2026-08-24 [1] RSPM (R 4.6.0)
 DBI            1.3.0      2026-02-25 [1] RSPM (R 4.6.0)
 dials        * 1.4.4      2026-06-22 [1] RSPM (R 4.6.0)
 DiceDesign     1.10       2023-12-07 [1] RSPM (R 4.6.0)
 digest         0.6.39     2025-11-19 [1] RSPM (R 4.6.0)
 dplyr        * 1.2.1      2026-04-03 [1] RSPM (R 4.6.0)
 e1071          1.7-17     2025-12-18 [1] RSPM (R 4.6.0)
 evaluate       1.0.5      2025-08-27 [1] RSPM (R 4.6.0)
 factoextra   * 2.2.0      2026-07-24 [1] RSPM (R 4.6.0)
 farver         2.1.2      2024-05-13 [1] RSPM (R 4.6.0)
 fastmap        1.2.0      2024-05-15 [1] RSPM (R 4.6.0)
 fontawesome    0.5.3      2024-11-16 [1] RSPM (R 4.6.0)
 forcats      * 1.0.1      2025-09-25 [1] RSPM (R 4.6.0)
 fs             2.1.0      2026-04-18 [1] RSPM (R 4.6.0)
 furrr          0.4.0      2026-03-31 [1] RSPM (R 4.6.0)
 future         1.76.0     2026-09-24 [1] RSPM (R 4.6.0)
 future.apply   1.20.2     2026-02-20 [1] RSPM (R 4.6.0)
 generics       0.1.4      2025-05-09 [1] RSPM (R 4.6.0)
 ggplot2      * 4.0.3      2026-04-22 [1] RSPM (R 4.6.0)
 ggrepel        0.9.8      2026-03-17 [1] RSPM (R 4.6.0)
 globals        0.20.0     2026-10-11 [1] RSPM (R 4.6.0)
 glue           1.8.1      2026-04-17 [1] RSPM (R 4.6.0)
 gower          1.0.2      2024-12-17 [1] RSPM (R 4.6.0)
 gt           * 1.3.0      2026-01-22 [1] RSPM (R 4.6.0)
 gtable         0.3.6      2024-10-25 [1] RSPM (R 4.6.0)
 gtExtras     * 0.6.2      2026-01-17 [1] RSPM (R 4.6.0)
 hardhat        1.4.3      2026-04-04 [1] RSPM (R 4.6.0)
 here         * 1.0.2      2025-09-15 [1] RSPM (R 4.6.0)
 hms            1.1.4      2025-10-17 [1] RSPM (R 4.6.0)
 htmltools      0.5.9      2025-12-04 [1] RSPM (R 4.6.0)
 htmlwidgets    1.6.4      2023-12-06 [1] RSPM (R 4.6.0)
 igraph         2.3.4      2026-09-30 [1] RSPM (R 4.6.0)
 infer        * 1.1.0      2025-12-18 [1] RSPM (R 4.6.0)
 ipred          0.9-16     2026-08-22 [1] RSPM (R 4.6.0)
 KernSmooth     2.23-26    2025-01-01 [2] CRAN (R 4.6.1)
 knitr          1.52       2026-09-06 [1] RSPM (R 4.6.0)
 lattice        0.22-9     2026-02-09 [2] CRAN (R 4.6.1)
 lava           1.9.3      2026-08-20 [1] RSPM (R 4.6.0)
 leaflet      * 2.2.3      2025-09-04 [1] RSPM (R 4.6.0)
 lifecycle      1.0.5      2026-01-08 [1] RSPM (R 4.6.0)
 listenv        1.1.0      2026-10-04 [1] RSPM (R 4.6.0)
 lubridate    * 1.9.5      2026-02-04 [1] RSPM (R 4.6.0)
 magrittr       2.0.5      2026-04-04 [1] RSPM (R 4.6.0)
 MASS           7.3-65     2025-02-28 [2] CRAN (R 4.6.1)
 Matrix         1.7-5      2026-03-21 [2] CRAN (R 4.6.1)
 mclust         6.1.3      2026-07-05 [1] RSPM (R 4.6.0)
 modeldata    * 1.6.0      2026-08-21 [1] RSPM (R 4.6.0)
 modelenv       0.2.0      2024-10-14 [1] RSPM (R 4.6.0)
 nnet           7.3-20     2025-01-01 [2] CRAN (R 4.6.1)
 otel           0.2.0      2025-08-29 [1] RSPM (R 4.6.0)
 paletteer      1.7.0      2026-01-08 [1] RSPM (R 4.6.0)
 parallelly     1.48.0     2026-06-29 [1] RSPM (R 4.6.0)
 parsnip      * 1.6.1      2026-09-27 [1] RSPM (R 4.6.0)
 pillar         1.11.1     2025-09-17 [1] RSPM (R 4.6.0)
 pkgconfig      2.0.3      2019-09-22 [1] RSPM (R 4.6.0)
 prettyunits    1.2.0      2023-09-24 [1] RSPM (R 4.6.0)
 processx       3.9.0      2026-04-22 [1] RSPM (R 4.6.0)
 prodlim        2026.03.11 2026-03-11 [1] RSPM (R 4.6.0)
 proxy          0.4-29     2025-12-29 [1] RSPM (R 4.6.0)
 ps             1.9.3      2026-04-20 [1] RSPM (R 4.6.0)
 purrr        * 1.2.2      2026-04-10 [1] RSPM (R 4.6.0)
 R6             2.6.1      2025-02-15 [1] RSPM (R 4.6.0)
 RColorBrewer   1.1-3      2022-04-03 [1] RSPM (R 4.6.0)
 Rcpp           1.1.2      2026-07-05 [1] RSPM (R 4.6.0)
 readr        * 2.2.0      2026-02-19 [1] RSPM (R 4.6.0)
 recipes      * 1.4.0      2026-08-24 [1] RSPM (R 4.6.0)
 rematch2       2.1.2      2020-05-01 [1] RSPM (R 4.6.0)
 rlang          1.3.0      2026-07-05 [1] RSPM (R 4.6.0)
 rpart          4.1.27     2026-03-27 [2] CRAN (R 4.6.1)
 rprojroot      2.1.1      2025-08-26 [1] RSPM (R 4.6.0)
 rsample      * 1.3.2      2026-01-30 [1] RSPM (R 4.6.0)
 rstudioapi     0.19.0     2026-06-11 [1] RSPM (R 4.6.0)
 S7             0.2.2      2026-04-22 [1] RSPM (R 4.6.0)
 scales       * 1.4.0      2025-04-24 [1] RSPM (R 4.6.0)
 secretbase     1.3.1      2026-09-25 [1] RSPM (R 4.6.0)
 sessioninfo    1.2.4      2026-06-04 [1] RSPM (R 4.6.0)
 sf           * 1.1-3      2026-09-11 [1] RSPM (R 4.6.0)
 stringi        1.8.9      2026-08-04 [1] RSPM (R 4.6.0)
 stringr      * 1.6.0      2025-11-04 [1] RSPM (R 4.6.0)
 survival       3.8-6      2026-01-16 [2] CRAN (R 4.6.1)
 tailor       * 0.1.0      2025-08-25 [1] RSPM (R 4.6.0)
 targets      * 1.12.0     2026-02-09 [1] RSPM (R 4.6.0)
 tibble       * 3.3.1      2026-01-11 [1] RSPM (R 4.6.0)
 tidyclust    * 0.3.2      2026-06-28 [1] RSPM (R 4.6.0)
 tidymodels   * 1.5.0      2026-04-23 [1] RSPM (R 4.6.0)
 tidyr        * 1.3.2      2025-12-19 [1] RSPM (R 4.6.0)
 tidyselect     1.2.1      2024-03-11 [1] RSPM (R 4.6.0)
 tidyverse    * 2.0.0      2023-02-22 [1] RSPM (R 4.6.0)
 timechange     0.4.0      2026-01-29 [1] RSPM (R 4.6.0)
 timeDate       4052.112   2026-01-28 [1] RSPM (R 4.6.0)
 tune         * 2.1.0      2026-04-17 [1] RSPM (R 4.6.0)
 tzdb           0.5.0      2025-03-15 [1] RSPM (R 4.6.0)
 units          1.0-1      2026-03-11 [1] RSPM (R 4.6.0)
 vctrs          0.7.3      2026-04-11 [1] RSPM (R 4.6.0)
 withr          3.0.3      2026-06-19 [1] RSPM (R 4.6.0)
 workflows    * 1.3.0      2025-08-27 [1] RSPM (R 4.6.0)
 workflowsets * 1.1.1      2025-05-27 [1] RSPM (R 4.6.0)
 xfun           0.61       2026-09-16 [1] RSPM (R 4.6.0)
 xml2           1.6.0      2026-06-22 [1] RSPM (R 4.6.0)
 yaml           2.3.12     2025-12-10 [1] RSPM (R 4.6.0)
 yardstick    * 1.4.0      2026-04-07 [1] RSPM (R 4.6.0)

 [1] /cloud/lib/x86_64-pc-linux-gnu-library/4.6
 [2] /opt/R/4.6.1/lib/R/library
 * ── Packages attached to the search path.
```

