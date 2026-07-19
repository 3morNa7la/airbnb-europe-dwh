# Airbnb Prices in European Cities — Medallion Architecture DWH

End-to-end data warehouse project built on the [Airbnb Prices in European Cities](https://www.kaggle.com/datasets/thedevastator/airbnb-prices-in-european-cities) dataset (10 cities × weekday/weekend snapshots), following the **Medallion Architecture** (Bronze → Silver → Gold) and ending in a **Power BI star-schema dashboard**.

## Architecture

```
raw Kaggle CSVs
      │
      ▼
┌───────────────┐   load as-is, no cleaning, ingestion manifest + checksums
│ 1_bronze_layer│──────────────────────────────► data/bronze/*.parquet
└───────────────┘
      │
      ▼
┌───────────────┐   union 20 files, rename, cast booleans, dedupe,
│ 2_silver_layer│   cap price outliers (99th pct per city), derived
└───────────────┘   features, validation ─────► data/silver/airbnb_master.*
      │
      ▼
┌───────────────┐   SQL star schema (1 fact + 5 dims) built in SQLite,
│ 3_gold_layer  │   populated and exported as CSVs ► data/gold/
└───────────────┘
      │
      ▼
┌────────────────────┐
│ 4_powerbi_dashboard│  .pbix report on the gold star schema
└────────────────────┘
```

## Star schema (gold)

- **fact_listing** — one row per listing observation; measures: price (capped + raw), price_per_person, capacity, bedrooms, cleanliness, satisfaction, distances, attraction/restaurant indices, lat/lng.
- **dim_city** — 10 cities + country.
- **dim_room** — room type / shared / private flags.
- **dim_host** — superhost, multi-listing, business-host flags + readable segment.
- **dim_day_type** — Weekday / Weekend.
- **dim_location_band** — banded distance-to-center and distance-to-metro.

## How to run

```bash
pip install -r requirements.txt

# 0. Download the Kaggle CSVs into 1_bronze_layer/raw_downloads/

# 1. Bronze — raw ingestion
cd 1_bronze_layer
python ingest_bronze.py --source ./raw_downloads --dest ../data/bronze

# 2. Silver — clean + master dataset
cd ../2_silver_layer
python build_silver.py

# 3. Gold — star schema (SQLite db + CSV exports for Power BI)
cd ../3_gold_layer
python build_gold.py

# 4. Power BI — open 4_powerbi_dashboard/README.md and build the .pbix
```

## Data cleaning decisions (silver)

| Rule | Why |
|---|---|
| Drop Kaggle's unnamed index column | Not a real attribute |
| Cast shared/private/superhost/multi/biz to booleans | Source mixes strings and 0/1 |
| Drop exact duplicates | Data quality |
| Cap `price` at the 99th percentile **per city** (raw kept in `price_raw`) | A few €10k+ listings distort averages and charts |
| Derive `price_per_person`, distance buckets, satisfaction bands | Dashboard slicers and fair cross-city comparison |
| Validate: price > 0, capacity 1–6, no nulls in keys | Fail fast before gold |

## Feature-enrichment decision (sprint hint)

`other_scripts/eda_correlations.py` measures how strongly each existing feature correlates with price. If correlations come out weak (|r| < 0.3), `other_scripts/airbnb_scraper_selenium.py` provides a Selenium template to enrich the data with amenities, review counts, ratings, property type and fees — done only where permitted and in compliance with the website's terms.

## Repo structure

```
1_bronze_layer/      raw CSV ingestion (no cleaning)
2_silver_layer/      cleaning + master dataset
3_gold_layer/        SQL star schema + build script
4_powerbi_dashboard/ final .pbix + build instructions
other_scripts/       EDA and Selenium scraping template
data/                bronze / silver / gold outputs (gitignore large files if needed)
```
