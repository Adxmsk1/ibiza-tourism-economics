# Power BI report for the Ibiza tourism economics project

The `.pbip` here is a Power BI project saved as text (TMDL for the model, PBIR JSON for the pages), and it opens in
Power BI Desktop with the data already loaded.

The report has a cover, five sections (the season, COVID, comparison with other resorts, the three Ibiza resorts, and
price and volume) and a summary page at the end. The commentary on each page is written by DAX measures, so it
changes with the slicers.

## Data source

The model loads the CSVs in `data/processed` by absolute path. If you move the folder, change the source under
Transform data > Data source settings, then refresh.

Screenshots of each page are in `output/powerbi_exports/`.

## Model

| Table | Grain |
|---|---|
| `dim_date` | month, 2000-2026, with a `season_phase` (Peak / Shoulder / Closed) |
| `dim_resort` | resort, with `is_ibiza` for the three Ibiza ones |
| `fact_island_flow` | month - island guests and nights, Spanish vs foreign |
| `fact_resort_monthly` | resort x month - guests, nights, occupancy, staff, hotels open |
| `fact_province_pricing` | month - Balearic ADR and RevPAR |
