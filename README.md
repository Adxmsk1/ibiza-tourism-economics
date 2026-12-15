# Ibiza tourism economics

Ibiza's hotels are often said to be among the most profitable in Spain. This project looks at whether that is because
they are fuller than hotels elsewhere or because they charge more, using monthly hotel guests, occupancy and room rates
from Spain's national statistics office (INE).

![COVID page](output/powerbi_exports/03_covid.png)

The project uses Python (requests, pandas, matplotlib), SQL in DuckDB, pytest and Power BI (DAX measures, with the model
and pages saved as TMDL and PBIR), plus PowerShell scripts that build and save the Power BI report.

## Data

The data comes from [INE](https://www.ine.es)'s hotel occupancy survey (EOH) and hotel profitability indicators (IRSH),
through the free Tempus3 API (`servicios.ine.es/wstempus`).

INE publishes these at three levels, and each one covers a different period.

- Island level, as "Islas De Ibiza-Formentera" (so it includes Formentera), with monthly guests and nights from 2000
  to 2026. The season and COVID pages use this.
- Resort level, for Eivissa (Ibiza Town), Sant Antoni (San Antonio) and Sant Josep (which covers Playa d'en Bossa),
  plus five comparison resorts in Mallorca and near Barcelona, with guests, nights, establishments, rooms, occupancy
  and staff. Most of it only starts in 2024, because INE introduced this breakdown recently.
- Province level, for all four Balearic islands together, with the average daily rate (ADR) and RevPAR from 2008 to
  2026. INE doesn't publish prices for anything smaller, so the price analysis covers the whole of the Balearics.

Column details and gaps are in [`data/processed/data_dictionary.md`](data/processed/data_dictionary.md).

## How it's put together

```
INE API -> scripts/ingest.py -> data/raw/*.csv
        -> scripts/build_db.py -> ibiza.duckdb (raw tables + views from sql/01_schema.sql)
        -> scripts/check_data.py (sql/03_checks.sql)
        -> scripts/export_processed.py -> data/processed/*.csv (star schema)
        -> Power BI
```

`sql/01_schema.sql` splits INE's long series names into separate columns and pivots everything to one row per place
per month. `sql/02_analysis.sql` has the analysis queries, including the price and volume bridge, which splits the
change in income into a price effect and a volume effect using nights multiplied by ADR, since INE doesn't publish
hotel revenue.

The Power BI project is in `powerbi/` (see [`powerbi/README.md`](powerbi/README.md)).

## Data quality and testing

`sql/03_checks.sql` has ten checks that run after every build, and the pipeline stops before the export if any of them
fail. Each one is a query that returns any rows breaking a rule, so an empty result means it has passed. These are the
most useful ones for INE data.

- Every measure has to be parsed. The pivot depends on matching INE's series names, so if INE renames one, the column
  comes out empty and this check fails before the report can show blanks.
- Every July and August has to be present. Winter months are sometimes missing because INE publishes nothing when
  most hotels are closed, so gaps there are expected, but a missing summer month would mean data has been lost.
- Guests and occupancy have to line up. They come from two different INE tables, so every resort and month in one
  has to appear in the other.
- RevPAR can never be above ADR. RevPAR is ADR multiplied by occupancy, so a higher RevPAR would mean the two series
  had been mixed up.

The others check for duplicates, that all eight resorts are loaded, that occupancy stays between 0 and 100 and that
there are no negative counts. `tests/` has a few pytest tests for the series name parsing, the pivot and the checks
themselves.

## What I found

There's more detail in [`output/narrative_report.md`](output/narrative_report.md).

- August gets about 134 times as many foreign guests as January. In San Antonio, 62 of the 77 hotels open in August
  are shut in April.
- Foreign guests in August fell from 320,705 in 2019 to 62,189 in 2020 because of COVID. The full-year total was back
  to the 2019 level by 2022 and has kept growing.
- Ibiza isn't the fullest. Three Mallorca resorts (Muro, Pollença and Alcúdia) fill more of their beds in peak season
  than any of Ibiza's three.
- The 2021-22 recovery came from visitors returning, while growth since 2023 has mostly come from higher prices, and
  Balearic ADR has roughly doubled since 2014.

## Running it

You need Python 3.11 or newer.

```
pip install -r requirements.txt
python scripts/run_pipeline.py            # build the database from data/raw, check it, export data/processed
python scripts/run_pipeline.py --ingest   # same, but pull fresh data from INE first
pytest                                    # unit tests
python scripts/run_analysis.py            # print the analysis queries
python scripts/export_chart_previews.py   # matplotlib previews in output/chart_previews
```

The Power BI report needs Power BI Desktop on Windows. Screenshots of every page are in
[`output/powerbi_exports/`](output/powerbi_exports/).

## Other projects

- [LGPS sector review](https://github.com/Adxmsk1/lgps-benchmark): nine years of Local Government Pension Scheme data
  modelled in dbt, with a written report
- [F1 budget cap](https://github.com/Adxmsk1/f1-budget-cap): whether the 2021 cost cap made Formula 1 more competitive,
  using the Jolpica F1 API, DuckDB and Power BI
- [The Journey of House](https://github.com/Adxmsk1/journey-of-house): seventeen years of house music releases from
  Discogs data
- [Tableau portfolio](https://github.com/Adxmsk1/tableau-portfolio): dashboards on chess, marathon running and ski
  jumping, built from data I downloaded and scraped myself
