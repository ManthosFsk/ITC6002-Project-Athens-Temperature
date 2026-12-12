# ITC6002 Exploring and Analyzing Data: forecasting daily maximum temperature

Project of the course ITC6002 (MSc in Data Science, Deree – The American College of Greece).
Authors: Manthos Foskolos and Sofia Iatroudi.

The project forecasts the **daily maximum temperature (TMAX) at Athens – Eleftherios Venizelos International Airport** for 2023 and 2024, using data from NOAA's Global Summary of the Day (GSOD). Everything (data loading, cleaning, Parts A–E) is in one notebook.

## Contents of the repository

```
ITC6002_Project.ipynb     the whole analysis: data loading, cleaning, Parts A to E, conclusions
README.md                 this file
DATA_SOURCES.md           source of the data, download date, stations used, terms of use
requirements.txt          Python packages
data/
  raw/gsod/               raw NOAA files, one per station and year (never edited; the notebook
                          downloads a file only if it is missing), and greek_stations.csv,
                          the list of candidate stations
  processed/              files written by the notebook (clean series, tables of the calculations)
figures/                  figures written by the notebook
report/                   the final report (Word and PDF)
presentation/             the slides (PowerPoint and PDF)
```

## How to run

1. Python 3.10 or newer. Install the packages: `pip install -r requirements.txt`.
2. Open `ITC6002_Project.ipynb` (Jupyter or VS Code) and use **Restart and Run All**. Run it from the folder that contains the notebook, because the paths (`data/...`, `figures/...`) are relative.
3. The raw NOAA files are included in `data/raw/gsod/`, so the notebook runs offline. A file that is missing is downloaded again (this needs internet).
4. **Part E (related stations)**: the list of candidate stations is in `data/raw/gsod/greek_stations.csv`, which is part of the repository, so `SEARCH_STATIONS` stays `False`. Only if that file is missing (or the period changes) set `SEARCH_STATIONS = True` in the cell of E2, run it once (it downloads one file per candidate station and year), then set it back to `False`.

## What the notebook does

| Part | Content |
|---|---|
| 0 | Settings, reading functions (°F to °C, missing code 9999.9), loading of the data |
| A | Description of the data; missing days, duplicates, order, consistency, outliers; the 11 missing days are filled by linear interpolation (chosen by a test on known days); plot and description of the cleaned series |
| B | Year 2023, forecast origin 31 January: level-only techniques (naïve, mean, SES), trend analysis and trend-adjusted forecasts (regression, Holt), seasonality analysis and seasonal adjustment (weekly) |
| C | The same for 2024, with the annual adjustment based on the monthly pattern of 2023 |
| D | Comparison of the two years: characteristics, accuracy, best techniques, quantification of the differences, possible explanations |
| E | 12-point series (the 1st day of each month of 2023) and 12 related stations: baseline (naïve), enhanced forecasts (mean change, offset, regression), evaluation and discussion |
| Conclusions | Main findings and limitations |

**Method.** All formulas are written out in the code and applied step by step (for example the columns `L_t`, `T_t`, `F_t` of Holt and the columns `F_t`, `e_t`, `A_t/F_t` of the evaluation tables). Library functions are used only to check the results (`assert`). The forecasts use only data up to the forecast origin; days filled by interpolation are not used to evaluate forecast errors.

## Files written by the notebook

- `data/processed/Venizelos_clean.csv`: the clean daily series (one row per calendar day, with the column `FILLED`).
- `data/processed/related_12points_2023.csv`: the 12 dates for Venizelos and the 12 related stations.
- `data/processed/calc_table_2023.csv` and `calc_table_2024.csv`: forecasts, errors and A/F ratios of every technique for every evaluated day (can be opened in Excel).
- `figures/`: the plots of the notebook.

## Data

NOAA NCEI, Global Surface Summary of the Day (GSOD). See `DATA_SOURCES.md` for the source, download date, stations and terms of use.