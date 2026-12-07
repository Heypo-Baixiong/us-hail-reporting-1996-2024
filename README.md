# Reporting Practices and the U.S. Hail Record, 1996–2024

An independent quantitative study by Haibo Tang

In 2010 the National Weather Service raised the hail-size criterion for severe thunderstorm warnings from 0.75 to 1 inch. How much of a trend in reported hail depends on which sizes are counted? I examined 328,653 land-hail reports in NOAA’s Storm Events Database and compared spring hail counts with Gulf of Mexico sea surface temperatures.

[One-page research summary (PDF)](Haibo_Tang_NOAA_Hail_Project_Summary.pdf) · [Executed notebook](Haibo_Tang_US_Hail_Record_1996-2024.ipynb) · [Annual analysis data](results/annual_series.csv) · [All result tables](results/)

## Findings

| Recorded hail diameter | Annual change in reports | 95% OLS interval |
| --- | ---: | ---: |
| All sizes | −150 | −272 to −29 |
| At least 1 inch | +77 | +5 to +150 |
| At least 1.25 inches | +29 | −3 to +60 |
| At least 2 inches | +16 | +8 to +24 |

Reports at exactly one inch accounted for +48 of the +77 annual slope. Among reports with positive diameters, the one-inch share had reached 30.8% by 2009 and rose to 38.9% in 2010. [Size distributions](results/hail_size_distribution.csv) · [Segmented fits](results/hail_1in_segmented.csv)

From 1996–2010 to 2011–2024, the May–June share of all weather reports fell by 2.94 percentage points. A one-inch minimum for land hail reduced the estimated decline to 1.34 points. The paired whole-year bootstrap interval for that 1.60-point reduction was 1.31 to 1.86 points (95%). The interval for the remaining change was −3.68 to +0.84 points. [Seasonal comparisons](results/may_june_comparisons.csv)

In an exploratory analysis of 14 springs (2011–2024), the year-adjusted correlations between Gulf sea surface temperature and spring hail of at least one inch were 0.49 for reports and 0.51 for episodes across the contiguous states and DC. Both stayed positive in leave-one-year-out fits. Adjusting separately for winter or spring Niño3.4 changed each correlation by less than 0.03. [Regional estimates](results/gulf_spring_hail.csv) · [Leave-one-out estimates](results/gulf_leave_one_out.csv) · [ENSO checks](results/gulf_hail_enso_check.csv)

## Data and reproduction

The [original data archive (ZIP, 436 MiB)](https://github.com/Heypo-Baixiong/us-hail-reporting-1996-2024/releases/download/data-v1/noaa-hail-inputs.zip) contains 29 annual NOAA Storm Events detail files, the NOAA ERSSTv5 monthly sea surface temperature field, two U.S. Census Bureau geography files, and a Natural Earth coastline. Extract the archive in the repository root to populate `data/`. The [input manifest](sources.csv) records the source URL and SHA-256 digest of each file. NOAA updates the ERSSTv5 download monthly. The archived copy preserves the version used in this study.

The 18 CSV files in [results](results/) include the annual series, hail-size distributions, seasonal comparisons, state densities, and model estimates. The seven [figures](figures/) are also embedded in the notebook.

With Python 3.11 or later, run the following commands from the repository root and then run all notebook cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab Haibo_Tang_US_Hail_Record_1996-2024.ipynb
```

The notebook reads inputs from `data/`, downloads missing files from the manifest, and flags checksum mismatches. With the original inputs in place, the analysis runs offline and regenerates the tables and figures.
