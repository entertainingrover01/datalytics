---
title: Object Storage as the Lake: S3 vs ADLS Gen2 vs GCS, Partitioning, and Parquet (Day 5 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-24
summary: Day 5 of the 30-day plan moves the taxi data out of a single file and into a lake: what object storage actually is, how S3, ADLS Gen2, and GCS compare, why partitioning decides query cost, and why Parquet beats CSV — with measured numbers, including the case where it does not.
slug: day-05-object-storage-as-the-lake
tags: ["Data Engineering", "S3", "Parquet", "DuckDB", "Learning"]
---

# Object Storage as the Lake: S3 vs ADLS Gen2 vs GCS, Partitioning, and Parquet (Day 5 of 30)

*This is Day 5 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Days 2 to 4 cleaned the taxi data, modelled it, and wrote a tested ingest script. Today the data leaves the single file behind and moves into its real home: object storage, laid out as a lake.*

![Three coloured streams flowing into a grid of partitioned blocks on dark water — the lake, split by date and zone](/static/images/30-day/day-05-hero.jpg)

## The lake is not a database

Day 4 ended with `trips_clean.parquet` — one file, on your disk, holding 6 clean rows. That works for an exercise. It does not work for a pipeline, for three reasons: one file cannot grow to billions of rows, one disk cannot be read by ten workers at once, and one filename cannot tell you which day's data it holds or whether it is raw or trusted.

The industry's answer is object storage, and almost every modern data platform is built on top of it. An object store holds blobs — files, called objects — addressed by a key inside a bucket (AWS S3, Google Cloud Storage) or a container (Azure Blob Storage). There are no real folders: `lake/silver/pickup_date=2026-11-01/file.parquet` is one flat key that *looks* like a path, and the slashes are a naming convention the tools agree to pretend are directories. That pretence turns out to be load-bearing — partitioning, in the next section, is entirely built on it.

What you get in exchange for giving up a filesystem: effectively unlimited capacity, durability designed around many copies across machines, and the ability for any number of readers — DuckDB on your laptop, Athena, Spark, Glue — to read the same objects in parallel. What you give up: there is no renaming a directory, no appending to a file in place, no locking. You write a whole new object, or you do not write at all. Pipelines are shaped by that trade, which is why today's exercise writes new files instead of editing old ones.

The three clouds' object stores are the same idea with different names and a few real differences:

| | AWS S3 | Azure ADLS Gen2 | Google Cloud Storage |
|---|---|---|---|
| Service | S3 buckets | Blob Storage with hierarchical namespace enabled | GCS buckets |
| Namespace | Flat keys with `/` prefixes | True hierarchical namespace — real directories, atomic renames | Flat keys with `/` prefixes |
| Consistency | Strong read-after-write | Strong | Strong |
| Storage classes | Standard, Infrequent Access, Glacier tiers | Hot, Cool, Cold, Archive | Standard, Nearline, Coldline, Archive |
| Billing shape | Per GB stored + requests + egress | Per GB stored + transactions + egress | Per GB stored + operations + egress |
| Natural query partner | Athena, Redshift Spectrum, Glue | Synapse, Databricks, Fabric OneLake | BigQuery, Dataproc, Dataflow |

Two of those rows deserve a pause. First, the namespace: ADLS Gen2 is the only one of the three with real directories, which is why renaming a whole partition folder is cheap on Azure and effectively a copy-and-delete on S3 and GCS. Second, the billing shape is the same on all three — you pay for what you store, for the requests you make, and for data that leaves the cloud — which means the layout of your files is a cost decision, not just an organisation decision. A query that scans a whole bucket costs more than one that reads one partition, on every cloud.

If you only remember one sentence from this section: **the lake is a pile of immutable files with meaningful names, and the names are the index.**

## Bronze, silver, gold — as folders

Day 3 introduced medallion architecture: bronze (raw, as it arrived), silver (cleaned, deduped, typed), gold (modelled for questions). In a lake, those layers are not tables or databases. They are prefixes:

![The lake as three layers — bronze, silver, gold — each a folder prefix, with the taxi data flowing from raw CSV to cleaned Parquet to the star schema](/static/images/30-day/day-05-lake-layout.png)

```
lake/
  bronze/trips/ingested_at=2026-11-20/trips.csv        # exactly as it arrived
  silver/trips/pickup_date=2026-11-01/pu_zone=132/...  # cleaned, 6 rows
  gold/fact_trips/ ...                                 # Day 3 star schema, as files
```

Each layer is a promise about what the files inside it contain. Bronze promises *nothing was changed* — the raw CSV, warts and all, so any later stage can be rebuilt from it. Silver promises the Day 2 cleaning rules ran: fares positive, distances positive, duplicates removed. Gold promises the data is shaped for a question, the way Day 3's star schema was. When a number looks wrong, you do not debug the whole pipeline — you walk down one layer at a time until the promise breaks. That is the whole operational value of medallion, and it costs nothing but folder names.

## Partitioning: the folder name is the filter

Look again at the silver path above: `pickup_date=2026-11-01/pu_zone=132/`. That is a Hive-style partition layout, and it is the single most consequential layout decision in a lake. The values that would normally be columns — the pickup date, the pickup zone — are moved *out* of the file and *into* the path, as `key=value` folders. A query engine that understands the layout reads the folder names first and skips every file whose folder does not match the filter. That is partition pruning, and it is the difference between reading 6 rows and reading 6 billion.

It works, on the taxi sample, exactly as advertised. The exercise below writes the 6 clean rows into 4 partition folders, and DuckDB's plan for a one-day query says it plainly:

```
EXPLAIN SELECT count(*) FROM read_parquet('lake/**/*.parquet', hive_partitioning=true)
WHERE pickup_date = DATE '2026-11-01';

  File Filters: pickup_date = '2026-11-01'::DATE
  Scanning Files: 2/4
```

Two of the four files were never opened. On 6 rows that saves nothing; on a lake with a year of daily partitions, the same filter skips 364 of 365 days before a single byte is read. That is also why the billing row above matters: on Athena and BigQuery you pay per byte scanned, so a partition filter is a direct saving, not just a speedup.

![A query filtering on pickup_date 2026-11-01 reads the two Nov 1 partition folders and skips the two Nov 2 folders — the plan shows Scanning Files: 2/4](/static/images/30-day/day-05-partition-pruning.png)

Choosing partition keys is a judgement call with two rules that pull in opposite directions:

- **Partition by what you filter on.** Date is the classic first key — almost every query has a date range — and then one low-cardinality column you filter often, like zone or region. The keys should match the questions, not the data: partition by the columns in your `WHERE` clauses.
- **Keep the number of partitions sane.** Each partition is at least one file, and each file has overhead. The 6-row sample makes the cost visible: 4 partitions, 4 files, about 3.3 KB each — roughly 13 KB of files holding 6 rows. Partition by a high-cardinality column (a timestamp, a user id) and you get thousands of tiny files, and the engine spends more time opening files than reading data. The usual guidance is to aim for files in the tens to hundreds of megabytes, and to never partition by something with thousands of distinct values.

One more property worth knowing: partitioning is a *layout* decision, not a *schema* decision. The partition columns do not live inside the Parquet files at all — the engine reconstructs them from the folder names when it reads. That is why the same file can be read with or without `hive_partitioning=true`, and why a file moved to the wrong folder silently gets the wrong date attached to its rows. Folder names are data. Treat a rename like a data edit, because it is one.

## File formats: why Parquet, and when it does not win

CSV is the format data arrives in, and it is a fine arrival format. It is a poor lake format: every value is text, so every read parses strings; there is no schema, so a column can change type row by row; and a query that needs one column still reads all of them. Parquet fixes all three by being columnar — values of one column stored together, typed, compressed, with statistics (min and max per chunk) that let a reader skip whole chunks without opening them. That last trick, predicate pushdown, is partition pruning's smaller sibling: it skips data *inside* a file the way pruning skips files.

The measured difference, on 200,000 synthetic taxi-like rows (5 columns, random values, median of 3 runs on the machine that wrote this article):

| | CSV | Parquet |
|---|---|---|
| File size | 3,684,939 bytes | 1,092,765 bytes (3.4x smaller) |
| Time to average one column | 58.3 ms | 5.4 ms (about 11x faster) |

Compression settings move the size further: Snappy, the fast default in many tools, gave 1,644,234 bytes on the same data; Zstd gave 1,092,765; uncompressed Parquet still came in at 3,378,874 — slightly smaller than CSV, because binary encoding alone beats text. The honest caveat, in both directions: compression ratios depend entirely on your data. A highly repetitive synthetic table compressed nearly 300x in an earlier test, which says nothing about real data. Benchmark your own files; the direction (Parquet smaller, Parquet faster for column reads) is the reliable part, the exact multiple is not.

And the case where Parquet does *not* win, because the article should say it: tiny files. The 6-row sample as a single Parquet file is 3,504 bytes; the same 6 rows as CSV are 564 bytes. Parquet carries a footer — schema, statistics, metadata — that costs roughly 3 KB before the first row is stored. Below a few thousand rows, that overhead dominates, and CSV is smaller. The format earns its keep at scale, not in a demo. The same logic is why the partitioned lake above is a teaching layout, not a production one: 4 files of 3.3 KB each is the small-files problem in miniature, and a real pipeline would write one file per partition per batch, sized in megabytes, not one file per 1–2 rows.

Where the other formats fit:

| Format | Layout | Reach for it when |
|---|---|---|
| CSV / JSON | Row-based, text | Data is arriving, or a human needs to read it |
| Parquet | Columnar | Analytics on the lake — the default choice |
| ORC | Columnar | Hive/Spark shops; similar to Parquet, better Hive integration |
| Avro | Row-based, binary | Streaming and schema evolution — writers and readers on different schema versions |
| Delta / Iceberg / Hudi | Table formats *on top of* Parquet | You need updates, deletes, and time travel (Day 25) |

## Day 5 exercise: land the dataset as a partitioned lake (30 minutes)

Same 6 clean rows, new home. Save `trips.csv` from Day 4, then `land_lake.py`:

```python
"""Day 5 exercise: land the cleaned taxi sample as partitioned Parquet.
Usage: python land_lake.py
Needs: pip install polars duckdb
"""
import os
import shutil

import duckdb
import polars as pl

KEY_COLUMNS = ["vendor_id", "pickup", "dropoff", "fare"]


def main() -> None:
    df = pl.read_csv("trips.csv", try_parse_dates=True)
    cleaned = df.filter(
        (pl.col("fare") > 0)
        & (pl.col("distance_mi") > 0)
        & (pl.col("dropoff") > pl.col("pickup"))
    ).unique(subset=KEY_COLUMNS, keep="first", maintain_order=True)
    cleaned = cleaned.with_columns(pl.col("pickup").dt.date().alias("pickup_date"))

    shutil.rmtree("lake", ignore_errors=True)
    cleaned.write_parquet("lake", partition_by=["pickup_date", "pu_zone"])
    for root, _, files in os.walk("lake"):
        for name in sorted(files):
            path = os.path.join(root, name)
            print(f"{path}  {os.path.getsize(path)} bytes")

    con = duckdb.connect()
    rows = con.execute(
        "SELECT pickup_date, pu_zone, count(*) AS n, sum(fare) AS total "
        "FROM read_parquet('lake/**/*.parquet', hive_partitioning=true) "
        "GROUP BY ALL ORDER BY ALL"
    ).fetchall()
    for row in rows:
        print(row)
    total = con.execute(
        "SELECT sum(fare) FROM read_parquet('lake/**/*.parquet', hive_partitioning=true)"
    ).fetchone()[0]
    print(f"Total fare: ${total:.2f}  (Day 3 gold total was $101.00)")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python land_lake.py
lake/pickup_date=2026-11-01/pu_zone=236/00000000.parquet  3319 bytes
lake/pickup_date=2026-11-01/pu_zone=132/00000000.parquet  3380 bytes
lake/pickup_date=2026-11-02/pu_zone=170/00000000.parquet  3319 bytes
lake/pickup_date=2026-11-02/pu_zone=132/00000000.parquet  3371 bytes
(datetime.date(2026, 11, 1), 132, 2, 35.5)
(datetime.date(2026, 11, 1), 236, 1, 8.0)
(datetime.date(2026, 11, 2), 132, 2, 30.5)
(datetime.date(2026, 11, 2), 170, 1, 27.0)
Total fare: $101.00  (Day 3 gold total was $101.00)
```

That output is real — this exact script was run to produce it. Three checks to do yourself before moving on:

1. **The totals match Day 3.** The per-partition sums are the same numbers the gold revenue-by-zone query returned on Day 3 ($35.50, $8.00, $30.50, $27.00), and the total is $101.00. Moving the data into a partitioned lake changed where it lives, not what it says. If those numbers ever disagree after a move, the move broke something — that is the check.
2. **Pruning works.** Run the `EXPLAIN` query from the partitioning section against your own `lake/` and confirm it says `Scanning Files: 2/4` for a one-day filter. If it scans 4/4, the partition columns are not being recognised — usually the `hive_partitioning=true` flag was left off, or the folders are not in `key=value` form.
3. **The small-files problem is visible.** Four files, 6 rows, ~13 KB total. Now imagine partitioning the same data by pickup *timestamp* instead of date: 6 partitions, 6 files, same 6 rows. That is the mistake to feel in your hands now, while it is cheap.

Stretch goal: write the same 6 rows as one unpartitioned Parquet file and as CSV, and compare sizes with `ls -l` — you should see the 3,504 vs 564 byte gap from the formats section. Then generate a larger synthetic table (200,000 rows, like the benchmark above) and watch the ratio flip: Parquet wins by 3x and reads 10x faster. Same formats, different scale, opposite answer — that is the lesson.

Tomorrow, Day 6: Ingestion Patterns — batch vs streaming, CDC, idempotency, and retries, and the incremental load that keeps the lake fresh without re-reading everything.
