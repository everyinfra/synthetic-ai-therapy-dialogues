# Synthetic AI Counseling & Therapy Conversations Corpus

> Multi-turn structured counseling dialogues for conversational AI safety and empathy evaluation — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,307,762-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,307,762` total rows, `113.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/synthetic-ai-therapy-dialogues/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `train.parquet` | 1,307,762 | 113.35 MB | [Download Parquet](https://github.com/everyinfra/synthetic-ai-therapy-dialogues/releases/d |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `train.parquet` | 1,307,762 | 113.35 MB | conversations, id, column2, column3, column4 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/synthetic-ai-therapy-dialogues/releases/download/v2026.12/train.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("train.parquet")
```

## Schema Preview (`train.parquet`)

| Column | Parquet Type |
| --- | --- |
| `conversations` | `VARCHAR` |
| `id` | `VARCHAR` |
| `column2` | `VARCHAR` |
| `column3` | `VARCHAR` |
| `column4` | `VARCHAR` |
| `column5` | `VARCHAR` |
| `column6` | `VARCHAR` |
| `column7` | `VARCHAR` |
| `column8` | `VARCHAR` |
| `column9` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-aither-b&utm_source=github&utm_medium=dataset&utm_campaign=synthetic-ai-therapy-dialogues) — Evaluate conversational AI models alongside live public mental-health discussions via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset thedevastator/synthetic-therapy-conversations-dataset and original public platform records) and enriched with reproducible refresh tooling._
