---
title: Python for Pipelines: pandas vs Polars, and Testing the Code That Moves Your Data (Day 4 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-23
summary: Day 4 of the 30-day plan puts Python to work on the same NYC taxi sample from Day 2: the same cleaning and dedupe in pandas and Polars side by side, eager vs lazy evaluation with real timings, and the tests that prove a pipeline did what it claims.
slug: day-04-python-for-pipelines
tags: ["Data Engineering", "Python", "pandas", "Polars", "Learning"]
---

# Python for Pipelines: pandas vs Polars, and Testing the Code That Moves Your Data (Day 4 of 30)

*This is Day 4 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Days 2 and 3 covered SQL and modeling; today Python joins the stack — the language that reads the files, runs the checks, and glues the pipeline together.*

![Two data streams, one teal and one amber, converging into a single stream with test checkpoints along it](/static/images/30-day/day-04-hero.jpg)

## Why Python, and why two libraries

SQL is the language of transformation *inside* the warehouse. But most of a pipeline lives outside it: reading a CSV someone dropped in a bucket, validating it, deduping it, writing Parquet. That is Python's job, and in data engineering it is usually done with a DataFrame library — a table with methods.

For a decade that meant pandas, full stop. Then Polars arrived: a DataFrame library written in Rust, built on Apache Arrow memory, with a lazy execution engine. It is not a pandas clone — it is a different design answering the same questions. Both are worth knowing, because the industry runs on pandas today and is steadily adopting Polars for new work.

The dataset is the Day 2 taxi sample — 8 rows, one duplicate, one bad fare of −$5.00 — now as a CSV file, `trips.csv`:

```csv
vendor_id,pickup,dropoff,pu_zone,do_zone,passengers,distance_mi,fare
1,2026-11-01 08:02:00,2026-11-01 08:20:00,132,236,2,3.2,14.50
1,2026-11-01 08:02:00,2026-11-01 08:20:00,132,236,2,3.2,14.50
2,2026-11-01 09:15:00,2026-11-01 09:40:00,132,170,1,5.1,21.00
1,2026-11-01 10:05:00,2026-11-01 10:12:00,236,132,3,1.1,8.00
2,2026-11-02 08:30:00,2026-11-02 08:55:00,132,236,2,4.0,18.50
1,2026-11-02 12:00:00,2026-11-02 12:30:00,170,132,1,6.8,27.00
2,2026-11-02 18:45:00,2026-11-02 19:10:00,132,170,4,2.5,12.00
1,2026-11-02 19:20:00,2026-11-02 19:22:00,132,236,1,0.0,-5.00
```

Every snippet below was run against pandas 3.1.1 and Polars 2.1.0, and the outputs shown are the actual outputs.

## The same task, both libraries

The task is the Day 2 cleaning logic, translated to Python: drop rows with a non-positive fare or distance, or a dropoff before pickup; dedupe on the business key (`vendor_id`, `pickup`, `dropoff`, `fare`); then average fare by pickup zone.

pandas first:

```python
import pandas as pd

df = pd.read_csv("trips.csv", parse_dates=["pickup", "dropoff"])
cleaned = df[(df["fare"] > 0) & (df["distance_mi"] > 0) & (df["dropoff"] > df["pickup"])]
deduped = cleaned.drop_duplicates(subset=["vendor_id", "pickup", "dropoff", "fare"])
print(len(df), len(cleaned), len(deduped))  # 8 7 6
print(deduped.groupby("pu_zone")["fare"].mean().round(2))
# pu_zone
# 132    16.5
# 170    27.0
# 236     8.0
# Name: fare, dtype: float64
```

And Polars:

```python
import polars as pl

df = pl.read_csv("trips.csv", try_parse_dates=True)
cleaned = df.filter(
    (pl.col("fare") > 0) & (pl.col("distance_mi") > 0) & (pl.col("dropoff") > pl.col("pickup"))
)
deduped = cleaned.unique(subset=["vendor_id", "pickup", "dropoff", "fare"])
print(df.height, cleaned.height, deduped.height)  # 8 7 6
print(deduped.group_by("pu_zone").agg(pl.col("fare").mean().round(2)).sort("pu_zone"))
# shape: (3, 2)
# ┌─────────┬──────┐
# │ pu_zone ┆ fare │
# │ ---     ┆ ---  │
# │ i64     ┆ f64  │
# ╞═════════╪══════╡
# │ 132     ┆ 16.5 │
# │ 170     ┆ 27.0 │
# │ 236     ┆ 8.0  │
# └─────────┴──────┘
```

Same 8 → 7 → 6 row counts, same averages. The differences are in how you say it:

| | pandas | Polars |
|---|---|---|
| Filter rows | Boolean mask: `df[condition]` | Expression: `.filter(pl.col(...) > 0)` |
| Dedupe | `.drop_duplicates(subset=[...])` | `.unique(subset=[...])` |
| Group + aggregate | `.groupby(...)[...].mean()` | `.group_by(...).agg(pl.col(...).mean())` |
| Row count | `len(df)` | `df.height` |
| Column reference | `df["fare"]` (a Series) | `pl.col("fare")` (an expression) |

That last row is the deep difference. In pandas, `df["fare"]` is data — a Series you already hold. In Polars, `pl.col("fare")` is a *description* of data — an expression that says "the fare column, when we get to it". Expressions compose: `pl.col("fare").mean().round(2)` is one instruction the engine can plan around, not three operations on three intermediate Series. That is what makes the next section possible.

Two pandas 3.x notes, both verified on 3.1.1: string columns now come back with dtype `str` instead of `object`; and copy-on-write is permanently on — modifying a slice can no longer silently modify the original, so the old `SettingWithCopyWarning` dance is gone.

## Eager vs lazy: the real difference

pandas is eager: every line runs the moment Python reaches it, each step building a complete new DataFrame. Four lines, four full passes, three throwaway intermediates. Simple to reason about, easy to debug — you can print the frame after any line.

Polars can work that way too (the code above is eager Polars). But its real mode is lazy: build the whole plan first, optimise it, then run it once. Swap `read_csv` for `scan_csv`, chain the same steps, and nothing executes until `.collect()`:

```python
import polars as pl

result = (
    pl.scan_csv("trips.csv", try_parse_dates=True)
    .filter((pl.col("fare") > 0) & (pl.col("distance_mi") > 0) & (pl.col("dropoff") > pl.col("pickup")))
    .unique(subset=["vendor_id", "pickup", "dropoff", "fare"])
    .collect()
)
print(result.height)  # 6
```

Before collecting, you can read the plan — the same habit as reading a query plan on Day 2:

```
UNIQUE[maintain_order: false, keep_strategy: Any] BY Some(["vendor_id", "pickup", "dropoff", "fare"])
  Csv SCAN [trips.csv]
  PROJECT */8 COLUMNS
  SELECTION: ((col("distance_mi") > 0.0) & (col("dropoff") > col("pickup"))) & (col("fare") > 0.0)
```

Read it bottom-up, like a query plan: scan the CSV, apply the filter *during the scan* (filter pushdown — the same free win Day 2 found in DuckDB), then dedupe. Three steps fused into one pass, no intermediate frames. On 8 rows that saves nothing measurable; on 8 million, it is the difference between a pipeline that fits in memory and one that does not. Polars can go further, streaming a lazy plan with `collect(streaming=True)` or `sink_parquet()` so data larger than RAM still flows through.

![pandas runs each step immediately, building a new DataFrame each time; Polars builds a lazy plan, optimises it, and runs it once on .collect()](/static/images/30-day/day-04-pandas-polars.png)

## Performance: measured, not asserted

Benchmarks for DataFrame libraries are easy to rig, so here is one small honest measurement instead of a claim: the same filter-plus-groupby job from this article, on a synthetic 2-million-row taxi-like table (three numeric columns), median of 5 runs each, on the machine that wrote this article:

| | Median |
|---|---|
| pandas (eager) | 113 ms |
| Polars (eager) | 96 ms |
| Polars (lazy) | 13 ms |

At 200,000 rows the same job took 15 ms (pandas), 12 ms (Polars eager), and 3 ms (Polars lazy) — everything is milliseconds, and the eager gap is small. Two honest readings. First, the lazy win is real here: the optimiser fuses the filter into the scan and the groupby, so the lazy plan does less work, not just faster work. Second, one filter-and-groupby is one workload, not a verdict — joins, string-heavy transforms, and wide tables will rank differently, and your own data is the only benchmark that counts.

Memory is similarly "it depends". On that 2-million-row numeric table, pandas and Polars both held 48 MB — identical, because plain numbers are stored the same way. The gap shows up elsewhere: string columns, nullable integers, and wide frames, where Polars' Arrow-backed storage is typically tighter, and in lazy mode, where intermediates are never materialised.

## When to pick which

| Situation | Pick |
|---|---|
| Glue, Spark (pandas API), or an existing pandas codebase | pandas — the incumbent, with the ecosystem (scikit-learn, statsmodels, every tutorial) |
| New greenfield ETL, local or in a Lambda/container | Polars — lazy plans, multithreaded execution, Parquet built in |
| Data larger than memory | Polars lazy/streaming — pandas needs chunking by hand |
| Quick exploration in a notebook | Either — pandas for Stack Overflow answers, Polars for speed |
| Sharing data with DuckDB, Arrow, or another engine | Polars — Arrow-native, so handoffs are zero-copy |

One practical gotcha that decided the exercise below: pandas cannot write Parquet on its own. `df.to_parquet()` needs `pyarrow` (or `fastparquet`) installed separately — without it you get an `ImportError` naming both engines. Polars writes Parquet natively, no extra install.

## Testing pipeline code: prove it, don't eyeball it

A pipeline that silently ships wrong data is worse than one that fails loudly — Day 1 said it, and today is where it becomes a habit. The strategy: a small fixture with known bad rows, one test per stage, exact expected numbers. The Day 2 sample is the perfect fixture — the duplicate and the bad fare are already in it, and the right answers are known: 8 rows in, 7 after cleaning, 6 after dedupe, fares summing to $101.00.

What to test, and why each one earns its place:

- **Row counts, at every stage.** The cheapest test there is, and the one that catches the most real bugs: a filter that dropped everything, a join that exploded rows, a dedupe key that was too narrow. Assert the exact number — 6, not "more than zero".
- **Dedupe.** After deduping, the key columns must contain no duplicates. Test the property, not just the count: `unique(subset=KEY).height == height`.
- **Null and range handling.** Fares and distances positive, dropoff after pickup. Test the boundary, not the average: `min() > 0` catches the one bad row an average would hide.
- **Schema.** Column names and types after the round trip. A Parquet file that renamed `fare` or turned datetimes into strings breaks the next stage, not this one — catch it here.
- **Bad-row handling.** The bad fare must be *gone from the output* — and in a real pipeline, logged or quarantined, not silently dropped. Today's exercise drops it; Day 7's lakehouse quarantines it.

![An ingest pipeline in four stages — ingest, clean, dedupe, write — with a test attached to each stage and the bad fare diverted to quarantine](/static/images/30-day/day-04-test-points.png)

The pattern that makes all of this testable is the main design lesson of the day: **keep transforms as pure functions of a DataFrame**. `clean(df)` takes a frame and returns a frame; it reads no files, writes no files, knows nothing about S3. That is what lets a test feed it an 8-row fixture and check the answer in milliseconds. File I/O lives in one thin `ingest()` wrapper, tested once end-to-end.

## Day 4 exercise: a tested ingest script (30 minutes)

Build the script the article has been describing. Save `trips.csv` from the top of this article, then `ingest.py`:

```python
"""Day 4 exercise: a tested ingest script for the NYC taxi sample.

Reads trips.csv, drops bad rows, dedupes, writes clean Parquet.
Usage: python ingest.py trips.csv trips_clean.parquet
"""
import sys

import polars as pl

KEY_COLUMNS = ["vendor_id", "pickup", "dropoff", "fare"]


def clean(df: pl.DataFrame) -> pl.DataFrame:
    """Drop bad rows: non-positive fares/distances, dropoff before pickup."""
    return df.filter(
        (pl.col("fare") > 0)
        & (pl.col("distance_mi") > 0)
        & (pl.col("dropoff") > pl.col("pickup"))
    )


def dedupe(df: pl.DataFrame) -> pl.DataFrame:
    """Keep the first row for each trip, keyed on the Day 2 business key."""
    return df.unique(subset=KEY_COLUMNS, keep="first", maintain_order=True)


def ingest(input_csv: str, output_parquet: str) -> pl.DataFrame:
    df = pl.read_csv(input_csv, try_parse_dates=True)
    cleaned = dedupe(clean(df))
    cleaned.write_parquet(output_parquet)
    return cleaned


if __name__ == "__main__":
    result = ingest(sys.argv[1], sys.argv[2])
    print(f"Wrote {result.height} rows to {sys.argv[2]}")
```

Then the tests, in `test_ingest.py` — note the fixture rebuilds the Day 2 sample in code, so the tests never depend on the CSV file existing:

```python
"""Tests for the Day 4 ingest script. Run with: pytest test_ingest.py -v"""
from datetime import datetime

import polars as pl
import pytest

from ingest import KEY_COLUMNS, clean, dedupe, ingest


@pytest.fixture
def raw():
    """The Day 2 taxi sample: 8 rows, one duplicate, one bad fare."""
    return pl.DataFrame(
        {
            "vendor_id": [1, 1, 2, 1, 2, 1, 2, 1],
            "pickup": [datetime(2026, 11, 1, 8, 2)] * 2
            + [datetime(2026, 11, 1, 9, 15), datetime(2026, 11, 1, 10, 5),
               datetime(2026, 11, 2, 8, 30), datetime(2026, 11, 2, 12, 0),
               datetime(2026, 11, 2, 18, 45), datetime(2026, 11, 2, 19, 20)],
            "dropoff": [datetime(2026, 11, 1, 8, 20)] * 2
            + [datetime(2026, 11, 1, 9, 40), datetime(2026, 11, 1, 10, 12),
               datetime(2026, 11, 2, 8, 55), datetime(2026, 11, 2, 12, 30),
               datetime(2026, 11, 2, 19, 10), datetime(2026, 11, 2, 19, 22)],
            "pu_zone": [132, 132, 132, 236, 132, 170, 132, 132],
            "do_zone": [236, 236, 170, 132, 236, 132, 170, 236],
            "passengers": [2, 2, 1, 3, 2, 1, 4, 1],
            "distance_mi": [3.2, 3.2, 5.1, 1.1, 4.0, 6.8, 2.5, 0.0],
            "fare": [14.50, 14.50, 21.00, 8.00, 18.50, 27.00, 12.00, -5.00],
        }
    )


def test_clean_drops_the_bad_fare(raw):
    cleaned = clean(raw)
    assert cleaned.height == 7
    assert cleaned["fare"].min() > 0
    assert cleaned["distance_mi"].min() > 0


def test_dedupe_keeps_six(raw):
    result = dedupe(clean(raw))
    assert result.height == 6
    assert result.unique(subset=KEY_COLUMNS).height == 6  # no duplicates left


def test_clean_keeps_valid_rows_untouched(raw):
    result = dedupe(clean(raw))
    assert result["fare"].sum() == 101.00  # 14.50 + 21 + 8 + 18.50 + 27 + 12 = 101.00


def test_ingest_writes_parquet(raw, tmp_path):
    csv_path = tmp_path / "trips.csv"
    parquet_path = tmp_path / "trips_clean.parquet"
    raw.write_csv(csv_path)
    result = ingest(str(csv_path), str(parquet_path))
    assert result.height == 6
    assert parquet_path.exists()
    back = pl.read_parquet(parquet_path)
    assert back.height == 6
    assert back.columns == raw.columns  # schema survives the round trip
    assert back["fare"].sum() == 101.00
```

Run it:

```
$ python ingest.py trips.csv trips_clean.parquet
Wrote 6 rows to trips_clean.parquet

$ pytest test_ingest.py -v
test_ingest.py::test_clean_drops_the_bad_fare PASSED
test_ingest.py::test_dedupe_keeps_six PASSED
test_ingest.py::test_clean_keeps_valid_rows_untouched PASSED
test_ingest.py::test_ingest_writes_parquet PASSED
4 passed in 0.28s
```

That output is real — this exact script and test file were run to produce it. One detail worth noticing: the first version of the fare-sum test asserted 100.50, and the test failed. The fares actually sum to 101.00. That is the whole point: the test caught an arithmetic slip before any reader did.

Stretch goal: rewrite `ingest.py` with pandas instead, and write the equivalent test. You will hit the Parquet gotcha above — decide for yourself whether installing `pyarrow` or converting to Polars for the write is the better answer. Keep both versions; Day 7's lakehouse builds on this script.

Tomorrow, Day 5: Object Storage as the Lake — S3 vs ADLS Gen2 vs GCS, partitioning, and Parquet.
