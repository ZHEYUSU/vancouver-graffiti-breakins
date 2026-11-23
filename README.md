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

## Spatial Data Construction

```mermaid
flowchart LR
    A["Commercial break-in records"] --> B["Aggregate to block-year level"]
    B --> C["Construct representative block location"]
    C --> D["Create 150 m buffer"]
    D --> E["Spatially match graffiti observations"]
    E --> F["Count nearby graffiti"]
    F --> G["Block-year analysis dataset"]
```

Commercial break-ins are aggregated to the block-year level for 2018-2024. A representative location is constructed for each block, and graffiti observations within a 150-metre buffer are counted as nearby graffiti exposure. Because the available graffiti data represent a single snapshot, the same graffiti measure is used across years for a given block.

## Empirical Strategy

```mermaid
flowchart TD
    A["Level-level OLS"] --> B["Log-log OLS"]
    B --> C["Add Neighbourhood FE"]
    C --> D["Add Year FE"]
    D --> E["Main specification"]
    E --> F["Day-Night interaction"]
    E --> G["Logistic regression"]
    F --> H["Time-of-day heterogeneity"]
    G --> I["Probability of any break-in"]
```

The first four specifications progressively build the main OLS specification. The Day–Night interaction examines heterogeneity by time of day, while the logistic model studies the probability that any commercial break-in occurs.

## Data Sources

[VPD GeoDASH](https://geodash.vpd.ca/opendata/) | [City of Vancouver Graffiti](https://opendata.vancouver.ca/explore/dataset/graffiti/information/)
