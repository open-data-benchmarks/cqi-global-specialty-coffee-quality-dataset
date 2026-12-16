# Coffee Quality Institute (CQI) Global Specialty Coffee Cupping Scores Dataset

> Official CQI Arabica & Robusta cupping scores (aroma, flavor, acidity, altitude, origin country) — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-2,678-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`2,678` total rows, `0.2 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/cqi-global-specialty-coffee-quality-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `arabica_data_cleaned.parquet` | 1,311 | 0.11 MB | [Download Parquet](https://github.com/open-data-benchmarks/cqi-global-specialty-coffee-qua |
| `merged_data_cleaned.parquet` | 1,339 | 0.11 MB | [Download Parquet](https://github.com/open-data-benchmarks/cqi-global-specialty-coffee-qua |
| `robusta_data_cleaned.parquet` | 28 | 0.01 MB | [Download Parquet](https://github.com/open-data-benchmarks/cqi-global-specialty-coffee-qua |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `arabica_data_cleaned.parquet` | 1,311 | 0.11 MB | column00, Species, Owner, Country.of.Origin, Farm.Name |
| `merged_data_cleaned.parquet` | 1,339 | 0.11 MB | column00, Species, Owner, Country.of.Origin, Farm.Name |
| `robusta_data_cleaned.parquet` | 28 | 0.01 MB | column00, Species, Owner, Country.of.Origin, Farm.Name |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/cqi-global-specialty-coffee-quality-dataset/releases/download/v2026.12/arabica_data_cleaned.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("arabica_data_cleaned.parquet")
```

## Schema Preview (`arabica_data_cleaned.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column00` | `VARCHAR` |
| `Species` | `VARCHAR` |
| `Owner` | `VARCHAR` |
| `Country.of.Origin` | `VARCHAR` |
| `Farm.Name` | `VARCHAR` |
| `Lot.Number` | `VARCHAR` |
| `Mill` | `VARCHAR` |
| `ICO.Number` | `VARCHAR` |
| `Company` | `VARCHAR` |
| `Altitude` | `VARCHAR` |
| `Region` | `VARCHAR` |
| `Producer` | `VARCHAR` |
| `Number.of.Bags` | `VARCHAR` |
| `Bag.Weight` | `VARCHAR` |
| `In.Country.Partner` | `VARCHAR` |
| `Harvest.Year` | `VARCHAR` |
| `Grading.Date` | `VARCHAR` |
| `Owner.1` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-coffee-d&utm_source=github&utm_medium=dataset&utm_campaign=cqi-global-specialty-coffee-quality-dataset) for structured `ecommerce` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset volpatto/coffee-quality-database-from-cqi and original public platform records) and enriched with reproducible refresh tooling._
