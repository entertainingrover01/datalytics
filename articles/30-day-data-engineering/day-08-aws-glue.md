---
title: AWS Glue — Serverless ETL, the Data Catalog, and Crawlers vs Partition Projection (Day 8 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-27
summary: Day 8 of the 30-day plan opens Week 2 on AWS: Glue turns the hand-rolled Python from Days 4 to 7 into a managed Spark ETL job, the Data Catalog turns folder names into a queryable table, and partition projection removes the crawler from the critical path — with the 9-row, $137.50 lake carried through unchanged.
slug: day-08-aws-glue
tags: ["Data Engineering", "AWS Glue", "ETL", "Learning"]
---

# AWS Glue — Serverless ETL, the Data Catalog, and Crawlers vs Partition Projection (Day 8 of 30)

*This is Day 8 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Week 1 ended with a working mini lakehouse: bronze, silver, and gold in DuckDB, 9 trips, $137.50, proven by a reconciliation check. Every step of it was a Python script you wrote and ran yourself. That was the point — but it is not how production ETL usually runs. This week is the AWS deep dive, and it starts with the service that replaces those scripts: Glue.*

![A raw file flows into a Glue job that reshapes it, then out to partitioned Parquet and a catalog card that describes the table](/static/images/30-day/day-08-hero.jpg)

## What Glue is: Spark without the cluster

AWS Glue is a serverless ETL service. You write the transformation — in PySpark, in Spark SQL, or in Glue's visual editor — and AWS runs it on Spark workers you never provision, patch, or shut down. No cluster to size, no executors to tune on day one, no 2am page because a node died. That is the whole pitch, and for batch ETL it is a good one: the job starts, reads from S3, transforms, writes back to S3, and stops. You pay only while it runs.

The billing unit is the DPU, a Data Processing Unit: 4 vCPU and 16 GB of memory. A Spark job needs at least 2 DPUs, and the console defaults new jobs to 10 — a default worth changing on purpose, not accepting blindly. Billing is per second with a 1-minute minimum for jobs on Glue 2.0 and later. The rate on AWS's own pricing page is $0.44 per DPU-hour, and its worked example is worth memorising: a job running 15 minutes on 6 DPUs costs 6 × 0.25 × $0.44 = **$0.66**. One honest caveat: the rate depends on the Glue version — Glue 6.0, released in August 2026, cut Spark DPU rates (to $0.308 in us-east-1 on the September 2026 price list), so check the pricing page before budgeting rather than quoting $0.44 from memory.

| Job type | What it runs | Minimum |
|---|---|---|
| Apache Spark | PySpark / Scala ETL, the default | 2 DPUs |
| Spark Streaming | The same job, continuously, on a stream | 2 DPUs |
| Python Shell | Plain Python, no Spark — orchestration, small transforms | 0.0625 DPU |
| Ray | Distributed Python for ML-flavoured workloads | 2 DPUs |

The taxi job in this article is the first row of that table: a Spark job that does in Glue what `glue_job_local.py` does on your laptop. The local version exists because a real Glue job needs an AWS account and a few minutes of setup; the concepts, the transforms, and the numbers are identical, and the exercise verifies them.

## Inside a Glue job: DynamicFrames and three transforms

A Glue Spark job reads data into a **DynamicFrame**, not a DataFrame. The difference is the reason Glue exists: a DynamicFrame tolerates messy, semi-structured source data. A column that is an integer in one file and a string in the next does not crash the job — it becomes a *choice type*, and you resolve it explicitly. That is the single most useful mental model for Glue: the job does not assume the source is clean; it gives you tools to declare what clean means.

Three of those tools do almost all the work in a first Glue job, and the exercise uses all three:

- **ResolveChoice.** The source sent `fare` as text — `"14.50"`, not `14.50`. A plain Spark read would either fail or silently keep it a string, and every downstream sum would break. `ResolveChoice` casts it: `("fare", "cast:double")`. The rule is to resolve types at the door, before any logic touches the column, because a type error found in a sum is always harder to trace than one found at the read.
- **ApplyMapping.** The rename step: `vendor_id` becomes `vendor`, `pickup` becomes `pickup_ts`, `fare` becomes `fare_usd`. It looks cosmetic, and it is not: the mapping is the contract between the source's names and the target table's schema, written down in one place. When the source renames a column next month, this is the one place that changes.
- **DropNullFields.** The source carries a `driver_note` column that is null on every row. `DropNullFields` removes it. Nulls in a lake are not free — they are a column every reader has to carry and every schema has to explain — so a field that is empty everywhere is a field that should not exist.

Two more Glue features deserve a line each, because they answer questions Week 1 already asked. **Job bookmarks** are Glue's version of Day 6's watermark: Glue remembers which data a job has already processed, so a rerun only reads the new partitions instead of re-reading the whole lake. And **Glue Data Quality** lets you attach rules to the job — `fare_usd > 0`, `pickup_ts` is not null — that fail the run when the data breaks them, instead of letting bad rows reach the lake quietly. Day 23 goes deeper on data quality; for now, know that the check belongs inside the job, not in a notebook afterwards.

Here is the job itself, as you would paste it into Glue Studio. It is the PySpark equivalent of the local script in the exercise — same three transforms, same partitioned write. It was syntax-checked, not run: running it needs a Glue job, an IAM role, and an S3 bucket, which is the setup the exercise replaces with DuckDB.

```python
import sys
from awsglue.transforms import ApplyMapping, DropNullFields, ResolveChoice
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

args = getResolvedOptions(sys.argv, ["JOB_NAME"])
sc = SparkContext()
glueContext = GlueContext(sc)
job = Job(glueContext)
job.init(args["JOB_NAME"], args)

# Read from the Catalog, not from a path: the table is the contract.
trips = glueContext.create_dynamic_frame.from_catalog(
    database="taxi_db", table_name="trips_raw"
)

# 1. The source sent fare as text; cast it at the door.
trips = ResolveChoice.apply(trips, specs=[("fare", "cast:double")])

# 2. Rename to the target schema, in one place.
trips = ApplyMapping.apply(
    trips,
    mappings=[
        ("vendor_id", "long", "vendor", "long"),
        ("pickup", "timestamp", "pickup_ts", "timestamp"),
        ("dropoff", "timestamp", "dropoff_ts", "timestamp"),
        ("pu_zone", "long", "pu_zone", "long"),
        ("do_zone", "long", "do_zone", "long"),
        ("passengers", "long", "passengers", "long"),
        ("distance_mi", "double", "distance_mi", "double"),
        ("fare", "double", "fare_usd", "double"),
    ],
)

# 3. Drop the column that is null on every row.
trips = DropNullFields.apply(trips)

glueContext.write_dynamic_frame.from_options(
    frame=trips,
    connection_type="s3",
    connection_options={
        "path": "s3://taxi-lake/glue_output/",
        "partitionKeys": ["pickup_date", "pu_zone"],
    },
    format="parquet",
)
job.commit()
```

One line in that script is the whole next section: `from_catalog(database="taxi_db", table_name="trips_raw")`. The job does not read a path. It reads a table. Something has to define that table — and that something is the Data Catalog.

## The Data Catalog: a table is a contract, not a folder

The AWS Glue Data Catalog is the metadata store for the lake: databases, tables, and partitions, with a schema and a location for each. A table in the Catalog is not data. It is a promise: *files at this S3 prefix, with these columns, partitioned by these keys, are this table.* Athena, Redshift Spectrum, EMR, and Glue ETL all read the same promise, which is why defining a table once makes it queryable from four services without copying anything.

Three facts about the Catalog matter in practice:

- **It is cheap.** The first 1 million metadata objects — tables, partitions, databases, statistics — are free, and beyond that it is $1.00 per 100,000 objects a month. A 9-row demo will never pay for the Catalog. A lake with a million partitions will, which is a reason to keep partition counts sane (Day 5's small-files warning, in Catalog form).
- **Partitions are registered separately from the table.** Adding a new partition folder to S3 does not make it visible to Athena. Something has to register it — a crawler, an `ALTER TABLE ADD PARTITION`, or `MSCK REPAIR TABLE` — or the query will silently miss the new data. Silent is the operative word: the query succeeds, returns fewer rows, and nothing looks wrong. That is the failure mode to fear, and the next section is about removing it.
- **The Catalog is also where schema drift shows up.** A crawler that finds a new column adds a schema version to the table. A table with thousands of schema versions is a crawler telling you, run after run, that the source keeps changing shape. Fix the source; do not keep re-crawling.

![The Glue job reads the silver lake, applies ResolveChoice, ApplyMapping, and DropNullFields, and writes partitioned Parquet while registering the table in the Data Catalog](/static/images/30-day/day-08-glue-job-flow.png)

## Crawlers vs partition projection: who registers the new partition?

When a new day's data lands — say a `pickup_date=2026-11-04` folder appears — Athena needs to know it exists. There are two ways to tell it, and choosing between them is one of the first real Glue decisions.

A **crawler** is a scheduled Glue job that scans S3, infers the schema, and registers any partitions it finds. It is the easy default: point it at a prefix, schedule it, forget it. It has two costs. The first is money — crawlers bill at the same $0.44 per DPU-hour as jobs, with a 10-minute minimum, so a crawler that finishes in 30 seconds still costs 2 × (10/60) × $0.44 = **$0.15** a run. The second is time and correctness: the table is only as fresh as the last crawler run, and a crawler that infers the schema can infer it wrong — `fare` as a string, a new column typed as something odd — and then every query inherits the mistake.

**Partition projection** removes the crawler from the path entirely. You tell Athena, in the table's properties, how partition values are constructed: the key is a date, formatted `yyyy-MM-dd`, ranging from `2026-11-01` to `NOW`, one day apart, at a location built from the template `s3://taxi-lake/glue_output/pickup_date=${pickup_date}/pu_zone=${pu_zone}/`. Athena then computes the partition locations itself at query time instead of looking them up in the Catalog. A new `2026-11-04` folder is queryable the moment it lands — no crawler run, no repair command, no stale table. The price is a constraint: projection only works when partitions follow a predictable pattern, which is exactly what a disciplined lake layout gives you (Day 5: partition by what you filter on, in `key=value` folders).

| | Crawler | Partition projection |
|---|---|---|
| New partition visible | After the next crawler run | Immediately, on landing |
| Cost per new partition | ≥ $0.15 a run (10-min minimum) | $0 |
| Schema changes | Detected (sometimes wrongly) | Not detected — you own the schema |
| Works when | Any layout, any pattern | Partitions follow a predictable pattern |
| Failure mode | Stale table, wrong inferred types | A partition outside the declared range is invisible |

The rule of thumb: use projection when your partitions are predictable dates or ids, which covers most lakes; keep a crawler for the genuinely irregular case — a source whose schema you do not control and that changes without warning. And when you do use a crawler, run it only when the schema might have changed, not on a fixed schedule out of habit.

![Two paths to a visible partition: a crawler scans S3 on a schedule and registers what it finds, while partition projection lets Athena compute the location from the table config the moment data lands](/static/images/30-day/day-08-crawler-vs-projection.png)

## Day 8 exercise: run the Glue job locally (30 minutes)

Same lake, new machinery. Save `glue_job_local.py` — it rebuilds the Day 7 silver lake as a raw source file (fare as text, plus an always-empty `driver_note` column), runs the three Glue transforms with Polars, writes partitioned Parquet to `glue_output/`, writes a local Data Catalog file (`catalog.json`, database `taxi_db`, table `trips_glue`, with the partition-projection config), and verifies the result with DuckDB:

```python
"""Day 8 exercise: a Glue-style ETL job, run locally.
Simulates an AWS Glue Spark job on the Day 7 silver lake (9 rows, $137.50):
  - ResolveChoice: fare arrives as text, cast to double
  - ApplyMapping: rename columns to the target schema
  - DropNullFields: drop driver_note (null on every row)
  - Write partitioned Parquet + a local Data Catalog file (catalog.json)
  - Verify with DuckDB: same 9 rows, same $137.50, partition pruning 2/6 files
Usage: python glue_job_local.py
Needs: pip install polars duckdb pyarrow
"""
import json
import os
import shutil

import duckdb
import polars as pl

# The 9 silver rows from Day 7, as they arrive from the source: fare is text,
# and every row carries a driver_note column that is always empty.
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


def main() -> None:
    with open("trips_raw.csv", "w") as f:
        f.write(RAW_CSV)

    # --- Glue job, step 1: read the source as a DynamicFrame would ---
    raw = pl.read_csv("trips_raw.csv", try_parse_dates=False, schema_overrides={"fare": pl.String})
    print(f"Source rows: {raw.height}, fare type on arrival: {raw['fare'].dtype}")

    # --- ResolveChoice: the source sent fare as text; cast it ---
    # (In Glue: ResolveChoice.apply(frame, specs=[("fare", "cast:double")]))
    df = raw.with_columns(
        pl.col("fare").cast(pl.Float64),
        pl.col("pickup").str.to_datetime("%Y-%m-%d %H:%M:%S"),
        pl.col("dropoff").str.to_datetime("%Y-%m-%d %H:%M:%S"),
    )

    # --- ApplyMapping: rename to the target schema ---
    df = df.rename(
        {
            "vendor_id": "vendor",
            "pickup": "pickup_ts",
            "dropoff": "dropoff_ts",
            "fare": "fare_usd",
        }
    )

    # --- DropNullFields: driver_note is null on every row, so it goes ---
    null_cols = [c for c in df.columns if df[c].null_count() == df.height]
    df = df.drop(null_cols)
    print(f"DropNullFields removed: {null_cols}")

    # --- Validity filter, same rules as Day 2 ---
    df = df.filter(
        (pl.col("fare_usd") > 0)
        & (pl.col("distance_mi") > 0)
        & (pl.col("dropoff_ts") > pl.col("pickup_ts"))
    )
    print(f"After job: {df.height} rows, total fare ${df['fare_usd'].sum():.2f}")

    # --- Write: partitioned Parquet, like a Glue S3 sink ---
    shutil.rmtree("glue_output", ignore_errors=True)
    df = df.with_columns(pl.col("pickup_ts").dt.date().alias("pickup_date"))
    df.write_parquet("glue_output", partition_by=["pickup_date", "pu_zone"])
    partitions = sorted(
        os.path.relpath(os.path.join(r, f), "glue_output")
        for r, _, files in os.walk("glue_output")
        for f in files
    )
    print(f"Partitions written: {len(partitions)}")
    for p in partitions:
        print(f"  glue_output/{p}")

    # --- Data Catalog: the table definition, as Glue would store it ---
    catalog = {
        "database": "taxi_db",
        "table": "trips_glue",
        "location": "s3://taxi-lake/glue_output/",
        "columns": [
            {"name": "vendor", "type": "bigint"},
            {"name": "pickup_ts", "type": "timestamp"},
            {"name": "dropoff_ts", "type": "timestamp"},
            {"name": "do_zone", "type": "bigint"},
            {"name": "passengers", "type": "bigint"},
            {"name": "distance_mi", "type": "double"},
            {"name": "fare_usd", "type": "double"},
        ],
        "partition_keys": [
            {"name": "pickup_date", "type": "date"},
            {"name": "pu_zone", "type": "bigint"},
        ],
        "partitions_registered": partitions,
        "partition_projection": {
            "projection.enabled": "true",
            "projection.pickup_date.type": "date",
            "projection.pickup_date.format": "yyyy-MM-dd",
            "projection.pickup_date.range": "2026-11-01,NOW",
            "projection.pickup_date.interval": "1",
            "projection.pickup_date.interval.unit": "DAYS",
            "storage.location.template": "s3://taxi-lake/glue_output/pickup_date=${pickup_date}/pu_zone=${pu_zone}/",
        },
    }
    with open("catalog.json", "w") as f:
        json.dump(catalog, f, indent=2)
    print("Catalog written: catalog.json (database taxi_db, table trips_glue)")

    # --- Verify: DuckDB reads the Glue output exactly like Athena would ---
    con = duckdb.connect()
    rows, total = con.execute(
        "SELECT count(*), sum(fare_usd) "
        "FROM read_parquet('glue_output/**/*.parquet', hive_partitioning=true)"
    ).fetchone()
    print(f"Glue output: {rows} rows, total fare ${total:.2f}  (silver was 9 rows, $137.50)")
    for row in con.execute(
        "SELECT pickup_date, pu_zone, count(*) AS n, sum(fare_usd) AS total "
        "FROM read_parquet('glue_output/**/*.parquet', hive_partitioning=true) "
        "GROUP BY ALL ORDER BY ALL"
    ).fetchall():
        print(f"  {row[0]} zone {row[1]}: {row[2]} rows, ${row[3]:.2f}")
    plan = con.execute(
        "EXPLAIN SELECT count(*) FROM read_parquet('glue_output/**/*.parquet', hive_partitioning=true) "
        "WHERE pickup_date = DATE '2026-11-01'"
    ).fetchall()
    for line in plan:
        if "Scanning Files" in str(line):
            print(f"  One-day query: {line[1].strip() if len(line) > 1 else line[0].strip()}")

    # --- Cost: AWS's own worked example, same arithmetic ---
    print("Cost check (AWS pricing page, $0.44 per DPU-hour):")
    print(f"  6 DPU x 15 min = ${6 * 0.25 * 0.44:.2f}  (AWS worked example)")
    print(f"  Default 10 DPU x 1-min minimum = ${10 * (1 / 60) * 0.44:.3f}")
    print(f"  Crawler floor: 2 DPU x 10-min minimum = ${2 * (10 / 60) * 0.44:.2f}")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python glue_job_local.py
Source rows: 9, fare type on arrival: String
DropNullFields removed: ['driver_note']
After job: 9 rows, total fare $137.50
Partitions written: 6
  glue_output/pickup_date=2026-11-01/pu_zone=132/00000000.parquet
  glue_output/pickup_date=2026-11-01/pu_zone=236/00000000.parquet
  glue_output/pickup_date=2026-11-02/pu_zone=132/00000000.parquet
  glue_output/pickup_date=2026-11-02/pu_zone=170/00000000.parquet
  glue_output/pickup_date=2026-11-03/pu_zone=132/00000000.parquet
  glue_output/pickup_date=2026-11-03/pu_zone=170/00000000.parquet
Catalog written: catalog.json (database taxi_db, table trips_glue)
Glue output: 9 rows, total fare $137.50  (silver was 9 rows, $137.50)
  2026-11-01 zone 132: 3 rows, $46.50
  2026-11-01 zone 236: 1 rows, $8.00
  2026-11-02 zone 132: 2 rows, $30.50
  2026-11-02 zone 170: 1 rows, $27.00
  2026-11-03 zone 132: 1 rows, $16.00
  2026-11-03 zone 170: 1 rows, $9.50
  One-day query: Scanning Files: 2/6
Cost check (AWS pricing page, $0.44 per DPU-hour):
  6 DPU x 15 min = $0.66  (AWS worked example)
  Default 10 DPU x 1-min minimum = $0.073
  Crawler floor: 2 DPU x 10-min minimum = $0.15
```

That output is real — this exact script was run to produce it. Three checks to do yourself before moving on:

1. **The total survived the job.** 9 rows and $137.50 in, 9 rows and $137.50 out, with the per-partition sums matching Day 7's silver ($46.50, $8.00, $30.50, $27.00, $16.00, $9.50). A transform that changes the total is a transform that changed the data, and the reconciliation check from Day 7 is what catches it.
2. **The schema changed, the data did not.** `fare` arrived as a string and left as a double; `driver_note` left entirely; the column names are the target schema's names. Open `catalog.json` and read it: it is the table Athena would query, and it lists exactly the 7 columns and 2 partition keys the job produced.
3. **Pruning still works.** A one-day query scans 2 of 6 files — the two Nov 1 partitions — exactly as it did on Day 5's lake. Moving the data through Glue did not flatten the layout, and the partition-projection config in `catalog.json` covers Nov 1 through `NOW`, so a Nov 4 partition would be readable without any crawler run.

Stretch goal: add a Data Quality rule to the local job — fail the run if any `fare_usd` is not positive, the way Glue Data Quality would — and then break it on purpose by editing one fare to −$5.00 in `trips_raw.csv` and watching the job refuse to write. A job that fails loudly on bad data is worth more than a job that loads it quietly.

Tomorrow, Day 9: S3 + Athena — serverless SQL on the lake, workgroups, and cost control, querying the table this article just registered.
