---
title: S3 + Athena — Serverless SQL on the Lake, CTAS, Workgroups, and Cost Control (Day 9 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-14
summary: Day 9 queries the table Day 8 registered: Athena runs serverless SQL straight over S3, charges $5 per TB scanned, and gets cheap through partition pruning, column pruning, and CTAS — with workgroups as the control that stops a careless query before it bills.
slug: day-09-s3-athena
tags: ["Data Engineering", "AWS Athena", "SQL", "Learning"]
---

# S3 + Athena — Serverless SQL on the Lake, CTAS, Workgroups, and Cost Control (Day 9 of 30)

*This is Day 9 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 8 ended with a registered table: `taxi_db.trips_glue`, 9 rows, $137.50, six partitions, sitting in the Glue Data Catalog. A table nobody queries is just metadata. Today it gets queried — by a service with no cluster, no setup, and a bill that depends entirely on how you write the SQL.*

![A query flows from the reader through Athena's engine to the partitioned lake in S3, with a workgroup gate checking the query before it runs](/static/images/30-day/day-09-hero.jpg)

## What Athena is: SQL without a warehouse

Amazon Athena is a serverless, interactive query service. You point it at data in S3, write SQL, and get results — there is no cluster to provision, no warehouse to load into, and nothing to shut down when you are done. Under the hood the current engine (Athena engine version 3) is Trino, so the SQL is standard Presto/Trino SQL: `SELECT`, `GROUP BY`, window functions, CTEs, joins across tables. If you can write the queries from Day 2, you can write Athena queries.

The important mental model is what Athena is *not*. It is not a database that owns your data — S3 owns the data, and Athena is a query engine that visits it. It is not a place to store results permanently — query results land in an S3 bucket you choose, and they expire unless you save them somewhere deliberate. And it is not free just because there is no server: Athena bills per query, on the data scanned. That last fact is the whole article. Everything below — Parquet, partitioning, CTAS, workgroups — is a technique for scanning less.

## The price of a query: $5 per TB scanned

Athena's pricing is one line: **$5.00 per terabyte of data scanned**, with a 10 MB minimum per query. There is no charge for the compute time as such, no per-hour rate, no charge for queries that fail before scanning. The bill is a direct function of the bytes the engine reads — which means the cheapest query is the one that reads the least, and the skill of using Athena is the skill of asking for less data.

That is why the lake layout from Days 5 and 8 matters so much. Two mechanisms decide how much a query scans:

- **Partition pruning.** A `WHERE pickup_date = DATE '2026-11-01'` lets Athena skip every file outside that partition. Day 8's one-day query scanned 2 of 6 files; the same filter on a year of daily partitions scans 1 of 365. The filter has to be on a partition key to work — filtering on a non-partition column reads everything and discards afterwards.
- **Column pruning.** Parquet stores each column separately, so a query that selects two columns reads only those two columns' chunks. `SELECT sum(fare_usd)` never reads `vendor`, `pickup_ts`, or `dropoff_ts`. This is the reason Day 5 chose Parquet over CSV: a CSV query reads every byte of every row; a Parquet query reads only the columns it names.

The exercise measures both on the real lake, from the Parquet files' own metadata — and one honest caveat up front: on this 9-row lake the files are kilobytes, the per-column overhead dominates, and every query costs a fraction of a cent. The byte counts below prove the *mechanism*; the dollar amounts use the same query shapes priced as if the lake were 1 TB, which is where the money actually lives.

| Query shape | Bytes scanned (measured) | Share of full scan | Cost at 1 TB scale |
|---|---|---|---|
| `SELECT *`, all files | 20,250 | 100% | $5.00 |
| `sum(fare_usd)`, all days | 401 | 2.0% | $0.10 |
| `sum(fare_usd)`, Nov 1 only | 137 | 0.7% | $0.034 |

The third row is the two prunings multiplied: one column out of nine, one day out of three. On a real lake the same multiplication is what turns a $5.00 query into a 3-cent one. The habit to build is reading every query as a scan estimate before running it: which partitions, which columns, and is there a smaller table that already has the answer?

## The table Athena reads: the Catalog contract from Day 8

Athena does not discover files by itself — it reads the table definition from the Glue Data Catalog, the same contract Day 8 wrote. In SQL, the table looks like this (the DDL is shown, not run: the exercise simulates Athena with DuckDB, and the table already exists in the local catalog file):

```sql
CREATE EXTERNAL TABLE taxi_db.trips_glue (
  vendor bigint,
  pickup_ts timestamp,
  dropoff_ts timestamp,
  do_zone bigint,
  passengers bigint,
  distance_mi double,
  fare_usd double
)
PARTITIONED BY (pickup_date date, pu_zone bigint)
STORED AS PARQUET
LOCATION 's3://taxi-lake/glue_output/';
```

Three things in that DDL deserve attention, because each one is a mistake people make in production:

- **`EXTERNAL`.** The table is a view over files Athena does not own. Dropping the table removes the metadata, not the data — which is the behaviour you want, and also the reason a `DROP TABLE` in Athena never deletes your lake.
- **`PARTITIONED BY`.** The partition keys are columns you query, but they are not stored inside the files — Athena reads them from the folder names (`pickup_date=2026-11-01/pu_zone=132/`). That is why filtering on them is free: no file content is read to evaluate the filter.
- **The table has to know its partitions.** A new folder landing in S3 is invisible until it is registered — by a crawler, by `ALTER TABLE ADD PARTITION`, or by `MSCK REPAIR TABLE`. Day 8's partition projection removes that step entirely for predictable layouts: Athena computes the partition locations from the table config at query time, so the Nov 4 folder is queryable the moment it lands. If you use projection, this DDL carries the projection properties instead of a crawler schedule.

## CTAS: pay for the aggregation once, query the small table after

The most expensive Athena habit is re-running the same aggregation over the raw lake every time someone opens a dashboard. **CTAS** — `CREATE TABLE AS SELECT` — is the fix: run the aggregation once, and write the result back to S3 as a new, small table.

```sql
CREATE TABLE taxi_db.gold_daily_revenue
WITH (format = 'PARQUET', external_location = 's3://taxi-lake/gold/daily_revenue/')
AS SELECT pickup_date, count(*) AS trips, sum(fare_usd) AS revenue
FROM taxi_db.trips_glue
GROUP BY pickup_date;
```

The CTAS itself is billed like any query — it scans the lake once, $5.00 at 1 TB scale. But what it creates is a 3-row table: Nov 1, 4 trips, $54.50; Nov 2, 3 trips, $57.50; Nov 3, 2 trips, $25.50. Every later query reads those 3 rows instead of the lake. The arithmetic is blunt: thirty dashboard refreshes against the raw lake cost 30 × $5.00 = **$150.00**; one CTAS plus thirty reads of the gold table cost $5.00 plus roughly nothing. CTAS is how Athena stops being a per-query tax and starts being a pipeline step — it is the same gold layer Day 7 built by hand, now built by the query engine itself.

Two CTAS details worth knowing before you use it in anger. First, the new table is registered in the Catalog automatically, so it is queryable immediately — no crawler, no repair. Second, Athena also has **UNLOAD**, the reverse direction: `UNLOAD (SELECT ...) TO 's3://...' WITH (format = 'PARQUET')` writes query results as files without creating a table, for when the consumer is another system rather than another query.

![Athena reads only the columns and partitions a query names, then a CTAS writes the aggregated result back to S3 as a small gold table that later queries read instead](/static/images/30-day/day-09-athena-flow.png)

## Workgroups: the control that stops a bad query before it bills

Partition pruning and CTAS are discipline. **Workgroups** are enforcement. A workgroup is a named query environment with its own settings: where results go, which engine version runs, and — the one that matters here — a per-query limit on data scanned, `bytes_scanned_cutoff_per_query`. A query whose estimate exceeds the limit is rejected before it scans anything, so the bill never happens.

In practice, teams use workgroups to separate concerns that should never share a budget: one workgroup per team, per environment, or per workload, each with its own limit and its own result bucket, with CloudWatch metrics and cost-allocation tags per workgroup so the spend is attributable. The `primary` workgroup is the default every query lands in unless you choose otherwise — which is exactly why the first thing to do on a shared account is to stop using `primary` and give each workload its own workgroup with a limit that matches it. A dashboard's workgroup gets a generous limit; an ad-hoc exploration workgroup gets a tight one; a junior analyst's first week gets the tightest of all.

The exercise simulates this with a `workgroup.json` carrying a 500-byte cutoff at demo scale. The same three questions from the pruning table, asked against that limit:

| Query | Estimated scan | Verdict |
|---|---|---|
| `SELECT *`, all files | 20,250 bytes | BLOCKED |
| `sum(fare_usd)`, all days | 401 bytes | ALLOWED |
| `sum(fare_usd)`, Nov 1 only | 137 bytes | ALLOWED |

Same question, three ways of asking it — only the wasteful one is refused. In production the numbers are TB-scale (a 100 GB per-query limit is a common starting point), but the shape is identical: the workgroup does not make queries cheaper, it makes expensive queries impossible by accident. The remaining risk is a query that is legitimately large — a backfill, a one-off investigation — and the answer there is a deliberate, temporary limit raise, not a permanently loose workgroup.

![Three ways of asking the same question against a workgroup limit: the full scan is blocked, the column-pruned and partition-pruned queries pass](/static/images/30-day/day-09-cost-pruning.png)

## Day 9 exercise: query the lake, build the gold table, enforce the limit (30 minutes)

Save `athena_local.py` — it rebuilds the Day 8 lake, runs the Athena-style SQL with DuckDB standing in for Athena's engine (the SQL is the same shape Athena runs), measures the pruning from real Parquet metadata, runs the CTAS, and enforces the workgroup cutoff:

```python
"""Day 9 exercise: S3 + Athena, run locally.
Simulates Amazon Athena on the Day 8 Glue output (9 rows, $137.50, 6 files):
  - Athena-style SQL on the partitioned lake (DuckDB stands in for Athena's
    Presto/Trino engine; the SQL is the same shape Athena runs)
  - Partition pruning + column pruning, measured from real Parquet metadata
  - CTAS: build a gold daily-revenue table from the lake, verify the total
  - Workgroups: a bytes-scanned limit that blocks the wasteful query and
    lets the pruned one through
  - Cost model: Athena bills $5.00 per TB scanned, 10 MB minimum per query
Usage: python athena_local.py
Needs: pip install polars duckdb pyarrow
"""
import glob
import json
import os
import shutil

import duckdb
import polars as pl
import pyarrow.parquet as pq

# The 9 silver rows from Day 7 / Day 8, as the Glue job wrote them.
RAW_CSV = """vendor_id,pickup,dropoff,pu_zone,do_zone,passengers,distance_mi,fare,driver_note
1,2026-11-01 08:02:00,2026-11-01 08:20:00,132,236,2,3.2,14.50,
2,2026-11-01 09:15:00,2026-11-01 09:40:00,132,170,1,5.1,21.00,
1,2026-11-01 10:05:00,2026-11-01 10:12:00,236,132,3,1.1,8.00,
1,2026-11-01 11:00:00,2026-11-01 11:30:00,132,170,2,3.8,11.00,
2,2026-11-02 08:30:00,2026-11-02 08:55:00,132,236,2,4.0,18.50,
1,2026-11-02 12:00:00,2026-11-02 12:30:00,170,132,1,6.8,27.00,
2,2026-11-02 18:45:00,2026-11-02 19:10:00,132,170,4,2.5,12.00,
1,2026-11-03 09:00:00,2026-11-03 09:25:00,132,236,2,4.1,16.00,
2,2026-11-03 14:10:00,2026-11-03 14:40:00,170,132,1,5.5,9.50,
"""

ATHENA_PRICE_PER_TB = 5.00  # $ per TB scanned (Athena pricing page)
ONE_TB = 1_000_000_000_000


def column_bytes(path, column):
    """Compressed bytes of one column chunk in one Parquet file (real metadata)."""
    rg = pq.ParquetFile(path).metadata.row_group(0)
    names = [rg.column(i).path_in_schema for i in range(rg.num_columns)]
    return rg.column(names.index(column)).total_compressed_size


def scan_estimate(files, columns):
    """Bytes Athena would scan: matching files x requested column chunks.

    Partition columns (pickup_date, pu_zone) cost nothing extra: Athena reads
    them from the folder names, not from the files.
    """
    total = 0
    for f in files:
        for c in columns:
            if c in ("pickup_date", "pu_zone"):
                continue
            total += column_bytes(f, c)
    return total


def main() -> None:
    # --- Rebuild the Day 8 lake (same 9 rows, same 6 partitions) ---
    raw = pl.read_csv(RAW_CSV.encode(), try_parse_dates=False, schema_overrides={"fare": pl.String})
    df = raw.with_columns(
        pl.col("fare").cast(pl.Float64),
        pl.col("pickup").str.to_datetime("%Y-%m-%d %H:%M:%S"),
        pl.col("dropoff").str.to_datetime("%Y-%m-%d %H:%M:%S"),
    )
    df = df.rename({"vendor_id": "vendor", "pickup": "pickup_ts", "dropoff": "dropoff_ts", "fare": "fare_usd"})
    df = df.drop([c for c in df.columns if df[c].null_count() == df.height])
    df = df.filter((pl.col("fare_usd") > 0) & (pl.col("distance_mi") > 0) & (pl.col("dropoff_ts") > pl.col("pickup_ts")))
    df = df.with_columns(pl.col("pickup_ts").dt.date().alias("pickup_date"))
    shutil.rmtree("athena_lake", ignore_errors=True)
    df.write_parquet("athena_lake", partition_by=["pickup_date", "pu_zone"])
    files = sorted(glob.glob("athena_lake/**/*.parquet", recursive=True))
    nov1 = [f for f in files if "2026-11-01" in f]
    print(f"Lake: {len(files)} files, {sum(os.path.getsize(f) for f in files):,} bytes on disk")

    con = duckdb.connect()

    # --- Query 1: daily revenue, the question Athena answers first ---
    print("\nDaily revenue (Athena-style SQL on the lake):")
    for row in con.execute(
        "SELECT pickup_date, count(*) AS trips, sum(fare_usd) AS revenue "
        "FROM read_parquet('athena_lake/**/*.parquet', hive_partitioning=true) "
        "GROUP BY ALL ORDER BY ALL"
    ).fetchall():
        print(f"  {row[0]}: {row[1]} trips, ${row[2]:.2f}")
    total = con.execute(
        "SELECT sum(fare_usd) FROM read_parquet('athena_lake/**/*.parquet', hive_partitioning=true)"
    ).fetchone()[0]
    print(f"  Total: ${total:.2f}  (silver was $137.50)")

    # --- Pruning, measured: how much less does Athena scan? ---
    all_cols = ["vendor", "pickup_ts", "dropoff_ts", "do_zone", "passengers", "distance_mi", "fare_usd"]
    full = sum(os.path.getsize(f) for f in files)
    fare_only = scan_estimate(files, ["fare_usd"])
    fare_nov1 = scan_estimate(nov1, ["fare_usd"])
    print("\nBytes scanned (from real Parquet metadata; dollars are the same shapes priced as if the lake were 1 TB):")
    print(f"  SELECT * over all files:      {full:>6,} bytes  (100% of full)  -> ${5.00 * full / full:.2f} at 1 TB scale")
    print(f"  fare_usd only, all days:      {fare_only:>6,} bytes  ({fare_only / full:.1%} of full)  -> ${5.00 * fare_only / full:.2f} at 1 TB scale")
    print(f"  fare_usd only, Nov 1 only:    {fare_nov1:>6,} bytes  ({fare_nov1 / full:.1%} of full)  -> ${5.00 * fare_nov1 / full:.3f} at 1 TB scale")
    plan_text = con.execute(
        "EXPLAIN SELECT count(*) FROM read_parquet('athena_lake/**/*.parquet', hive_partitioning=true) "
        "WHERE pickup_date = DATE '2026-11-01'"
    ).fetchall()[0][1]
    for plan_line in plan_text.splitlines():
        if "Scanning Files" in plan_line:
            print(f"  One-day query: {plan_line.strip(' │')}")

    # --- CTAS: pay for the aggregation once, query the small table after ---
    print("\nCTAS: CREATE TABLE gold_daily_revenue AS (daily totals):")
    con.execute("CREATE OR REPLACE TABLE gold_daily_revenue AS SELECT pickup_date, count(*) AS trips, sum(fare_usd) AS revenue FROM read_parquet('athena_lake/**/*.parquet', hive_partitioning=true) GROUP BY ALL ORDER BY ALL")
    for row in con.execute("SELECT * FROM gold_daily_revenue ORDER BY pickup_date").fetchall():
        print(f"  {row[0]}: {row[1]} trips, ${row[2]:.2f}")
    ctas_total = con.execute("SELECT sum(revenue) FROM gold_daily_revenue").fetchone()[0]
    print(f"  CTAS total: ${ctas_total:.2f}  (lake total was $137.50)")
    shutil.rmtree("gold", ignore_errors=True)
    con.execute("COPY gold_daily_revenue TO 'gold' (FORMAT PARQUET, PARTITION_BY (pickup_date))")
    print("  CTAS written to gold/ as Parquet (in Athena this lands in S3)")

    # --- Workgroups: the cost control, enforced before the query runs ---
    workgroup = {"name": "taxi-demo", "bytes_scanned_cutoff_per_query": 500}
    with open("workgroup.json", "w") as f:
        json.dump(workgroup, f, indent=2)
    cutoff = workgroup["bytes_scanned_cutoff_per_query"]
    print(f"\nWorkgroup '{workgroup['name']}': cutoff {cutoff} bytes scanned per query (demo scale):")
    for label, estimate in [
        ("SELECT * (all columns, all files)", full),
        ("SELECT sum(fare_usd) (one column, all files)", fare_only),
        ("SELECT sum(fare_usd) WHERE pickup_date = Nov 1", fare_nov1),
    ]:
        verdict = "ALLOWED " if estimate <= cutoff else "BLOCKED "
        print(f"  [{verdict}] {estimate:>6,} bytes  {label}")
    print("  (In production the same control is a TB-scale limit, e.g. 100 GB per query.)")

    # --- Cost: the 1 TB worked example, same arithmetic as the article ---
    print("\nCost check (Athena $5.00 per TB scanned, 10 MB minimum per query):")
    print(f"  1 TB table, SELECT *:            ${1.0 * ATHENA_PRICE_PER_TB:.2f}")
    print(f"  1 TB table, 2 of 20 columns:     ${0.10 * ATHENA_PRICE_PER_TB:.2f}  (column pruning, equal-size columns)")
    print(f"  + 1 of 30 days (partition filter): ${0.10 / 30 * ATHENA_PRICE_PER_TB:.3f}")
    print(f"  CTAS once ($5.00) + 30 daily reads of the 3-row gold table (~$0.00): beats 30 x $5.00 = $150.00")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python athena_local.py
Lake: 6 files, 20,250 bytes on disk

Daily revenue (Athena-style SQL on the lake):
  2026-11-01: 4 trips, $54.50
  2026-11-02: 3 trips, $57.50
  2026-11-03: 2 trips, $25.50
  Total: $137.50  (silver was $137.50)

Bytes scanned (from real Parquet metadata; dollars are the same shapes priced as if the lake were 1 TB):
  SELECT * over all files:      20,250 bytes  (100% of full)  -> $5.00 at 1 TB scale
  fare_usd only, all days:         401 bytes  (2.0% of full)  -> $0.10 at 1 TB scale
  fare_usd only, Nov 1 only:       137 bytes  (0.7% of full)  -> $0.034 at 1 TB scale
  One-day query: Scanning Files: 2/6

CTAS: CREATE TABLE gold_daily_revenue AS (daily totals):
  2026-11-01: 4 trips, $54.50
  2026-11-02: 3 trips, $57.50
  2026-11-03: 2 trips, $25.50
  CTAS total: $137.50  (lake total was $137.50)
  CTAS written to gold/ as Parquet (in Athena this lands in S3)

Workgroup 'taxi-demo': cutoff 500 bytes scanned per query (demo scale):
  [BLOCKED ] 20,250 bytes  SELECT * (all columns, all files)
  [ALLOWED ]    401 bytes  SELECT sum(fare_usd) (one column, all files)
  [ALLOWED ]    137 bytes  SELECT sum(fare_usd) WHERE pickup_date = Nov 1
  (In production the same control is a TB-scale limit, e.g. 100 GB per query.)

Cost check (Athena $5.00 per TB scanned, 10 MB minimum per query):
  1 TB table, SELECT *:            $5.00
  1 TB table, 2 of 20 columns:     $0.50  (column pruning, equal-size columns)
  + 1 of 30 days (partition filter): $0.017
  CTAS once ($5.00) + 30 daily reads of the 3-row gold table (~$0.00): beats 30 x $5.00 = $150.00
```

That output is real — this exact script was run to produce it. Three checks to do yourself before moving on:

1. **The total survived the query layer.** Daily revenue sums to $137.50, and the CTAS table sums to $137.50 too — the lake, the query, and the gold table all agree, which is the Day 7 reconciliation check in its Athena form. A CTAS that changes the total is a CTAS with a wrong query, and the check is what catches it.
2. **The pruning is measured, not asserted.** The byte counts come from the Parquet files' own metadata: the fare-only scan reads 401 bytes against a 20,250-byte full scan, and the Nov 1 fare-only scan reads 137. Open any file with `pyarrow.parquet` and check the column chunk sizes yourself — and remember the caveat from the pricing section: on a 9-row lake the per-chunk overhead dominates, so these ratios demonstrate the mechanism; the dollars are the same shapes at 1 TB.
3. **The workgroup actually gates.** Lower the cutoff in `workgroup.json` to 100 bytes and rerun: all three queries block, because even the cheapest one scans 137 bytes. Raise it to 150 and only the one-day query passes; at 500 the column-pruned one passes too. The cutoff is a policy choice, and setting it is a decision about which questions your team is allowed to ask — set it from the queries the workgroup actually needs, not from a round number.

Stretch goal: add a second CTAS — revenue by `pu_zone` (zone 132: $93.00, zone 170: $36.50, zone 236: $8.00) — and then query the two gold tables instead of the lake to answer "which zone earned the most per trip?" A gold layer that answers the business question without touching the raw lake is the whole point of building one.

Tomorrow, Day 10: Amazon Redshift — RA3 vs Serverless, distribution styles, and sort keys, and when a warehouse earns its keep over Athena.
