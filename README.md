# Vancouver Graffiti and Commercial Break-ins

An ECON 326 project exploring the spatial association between graffiti and commercial break-ins in Vancouver.

## Workflow

1. Download the original crime and graffiti data from the sources below. Save them as `crimedata_csv_AllNeighbourhoods_AllYears.csv` and `graffiti.xlsx` in the project folder.
2. Run `data_cleaning.Rmd` in RStudio to generate the cleaned datasets. Required packages: `readxl`, `writexl`, and `tidyverse`.
3. Use the cleaned datasets for spatial matching, regression, and visualization. This analysis stage is being revised and will be added later.

The cleaned files are included, so you can skip steps 1–2 to use them directly. Current source downloads may differ from the original snapshots.

## Cleaned Data

- `crime_clean.csv` — Commercial break-in records.
- `graffiti_clean.xlsx` — Graffiti counts and coordinates.

## Data Sources

[VPD GeoDASH](https://geodash.vpd.ca/opendata/) | [City of Vancouver Graffiti](https://opendata.vancouver.ca/explore/dataset/graffiti/information/)
