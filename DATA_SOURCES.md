# Data sources

## Source
NOAA National Centers for Environmental Information (NCEI), **Global Surface Summary of the Day (GSOD)**.
- Files: `https://www.ncei.noaa.gov/data/global-summary-of-the-day/access/<year>/<station ID>.csv`
- Documentation: `https://www.ncei.noaa.gov/data/global-summary-of-the-day/doc/readme.txt`
- Station list: `https://www.ncei.noaa.gov/pub/data/noaa/isd-history.csv` (used to find the Greek stations and their coordinates and elevation)
- Suggested citation: NOAA National Centers for Environmental Information. 1999. Global Surface Summary of the Day - GSOD. 1.0. [indicate subset used]. NOAA National Centers for Environmental Information.

## Download
- Date the files of the main station were saved: 2026-11-27 (the notebook downloads a file only if it is not already in `data/raw/gsod/`).
- Period: 2023-01-01 to 2024-12-31. One CSV file per station and year, saved as `<station name>_<year>.csv`.

## How the values are produced
- GSOD summarises the synoptic and hourly observations of NOAA's Integrated Surface Database into one row per station and day.
- Temperatures are in °F with one decimal, and 9999.9 means missing. The notebook converts to °C: `C = (F − 32) × 5/9`, rounded to 1 decimal.
- A day without data has no row (the 11 missing days of Venizelos are all in 2024).
- `MAX_ATTRIBUTES` of the main station: {'*': 720}. The flag `*` means that the maximum was derived from the hourly data and not taken from an explicit maximum-temperature report.

## Stations
| Role | Station ID | Name in the notebook | NOAA name | Latitude | Longitude | Elevation (m) | Distance from Venizelos (km) |
|---|---|---|---|---|---|---|---|
| Main station (Parts A–E) | 16716199999 | Venizelos | ELEFTHERIOS VENIZELOS INTL | 37.936 | 23.944 | 94 | |
| Check station (Part A, flagged days) | 16716099999 | Hellinikon | ATHINAI | 37.882 | 23.735 | 21 | |
| Related station 1 (Part E) | 16715099999 | Tatoi_Dekelia | TATOI / DEKELIA | 38.109 | 23.784 | 239 | 24 |
| Related station 2 (Part E) | 16718099999 | Elefsis | ELEFSIS | 38.064 | 23.556 | 44 | 37 |
| Related station 3 (Part E) | 16699099999 | Tanagra | TANAGRA | 38.34 | 23.565 | 148 | 56 |
| Related station 4 (Part E) | 16726499999 | Syros_Dimitrios_Vikelas | SYROS / DIMITRIOS VIKELAS | 37.423 | 24.951 | 72 | 105 |
| Related station 5 (Part E) | 16684099999 | Skiros | SKIROS | 38.968 | 24.487 | 13 | 124 |
| Related station 6 (Part E) | 16693199999 | Desfina | DESFINA | 38.417 | 22.529 | 765 | 135 |
| Related station 7 (Part E) | 16726399999 | Mikonos | MIKONOS | 37.435 | 25.348 | 123 | 136 |
| Related station 8 (Part E) | 16710099999 | Tripolis | TRIPOLIS | 37.531 | 22.404 | 644 | 143 |
| Related station 9 (Part E) | 16642199999 | Paros | PAROS | 37.017 | 25.133 | 36 | 146 |
| Related station 10 (Part E) | 16734199999 | Cyclades_Islands | CYCLADES ISLANDS | 37.083 | 25.367 | 3 | 157 |
| Related station 11 (Part E) | 16665099999 | Nea_Anchialos | NEA ANCHIALOS | 39.22 | 22.794 | 25 | 174 |
| Related station 12 (Part E) | 16726099999 | Kalamata | KALAMATA | 37.068 | 22.026 | 8 | 195 |

The related stations were chosen by a rule fixed before the forecasts (see E2): all 12 first-of-month dates of 2023 present, the 12 closest to Venizelos, at least 8 km apart.

## Terms of use
- The GSOD files are free to download. GSOD documentation says that the data are based on data exchanged under the World Meteorological Organization (WMO) World Weather Watch Programme according to WMO Resolution 40 (Cg-XII), which allows WMO member countries to place restrictions on the use or re-export of their data for commercial purposes outside the receiving country.
- This project is academic coursework (non-commercial). The raw files are downloaded by the notebook, are not edited, and should be cited as above if used again.
- Before any commercial or public re-use of the data, check the current conditions on the NCEI pages above.

## Limits of the source
- NOAA states that the time of the maximum-temperature report varies by country and region, so a value is sometimes not the maximum of the calendar day.
- Stations differ in the precision of the reported value (whole degrees or tenths).
