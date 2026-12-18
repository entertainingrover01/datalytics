---
title: Microsoft Fabric — OneLake, Lakehouse vs Warehouse, and the One-Copy Pitch (Day 17 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-18
summary: Day 17 puts the Azure pieces from Days 15-16 into one SaaS product. Microsoft Fabric runs Data Factory pipelines, Spark notebooks, a T-SQL warehouse, real-time analytics, and Power BI on a single lake — OneLake — where every table is Delta Parquet and every engine reads the same copy. The exercise reads the 9-trip, $137.50 lake three ways (lakehouse SQL endpoint, warehouse, Direct Lake) plus a shortcut, and prices the capacity-unit model honestly, F2 to F64.
slug: day-17-microsoft-fabric
tags: ["Data Engineering", "Microsoft Fabric", "OneLake", "Lakehouse", "Power BI", "Learning"]
---

# Microsoft Fabric — OneLake, Lakehouse vs Warehouse, and the One-Copy Pitch (Day 17 of 30)

*This is Day 17 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 15 assembled Azure from parts: Data Factory pipelines, Synapse pools. Day 16 went deep on Databricks and the Delta protocol underneath it. Today Microsoft's answer to "why is this five products?" — Microsoft Fabric, a single SaaS analytics platform where ingestion, Spark, SQL warehousing, real-time analytics, and Power BI share one storage layer and one capacity bill. The Fabric lesson in one sentence: one copy of the data, in open Delta format, read by every engine — and the interesting questions are what that unification costs and what it quietly takes away.*

![One central lake with five workload nodes streaming into it, each a different colour, over a dark blue grid](/static/images/30-day/day-17-hero.png)

## Fabric as unified SaaS: one product, one capacity, one lake

Fabric is best understood as a repackaging with a real idea inside it. The workloads will look familiar from the last two days: **Data Factory** (pipelines and dataflows — Day 15's ADF, reborn inside Fabric), **Data Engineering** (Spark notebooks and lakehouses — the Synapse Spark / Databricks shape from Day 16), **Data Warehouse** (a T-SQL warehouse — the successor to Synapse dedicated SQL pools), **Real-Time Intelligence** (event streams and a KQL eventhouse), **Data Science**, and **Power BI** (semantic models and reports) sitting on top of all of it. What changed is the packaging: instead of provisioning each service in Azure, wiring identities and networking between them, and reconciling five bills, you get one SaaS tenant, workspaces as the organizing unit, and a single pool of compute — a **capacity** — that every workload draws from.

That is a genuine operational simplification, and also a trade: Microsoft runs the control plane and much of the tuning, so network topology, engine versions, and scaling knobs are increasingly "the platform decides." Teams that loved ADF + Synapse's granularity may see fewer levers; teams that just want pipelines, tables, and reports without a platform team see the product Azure analytics always should have been.

## OneLake: a single lake, Delta everywhere, shortcuts instead of copies

The real idea inside the repackaging is **OneLake**: one logical data lake per tenant, built on ADLS Gen2, where every workload's data lands by default. Tabular data is stored as **Delta Parquet** — the same open format Day 16's Databricks wrote — so a table created by a Spark notebook is natively readable by the SQL engine and by Power BI, with no export, conversion, or second copy. This is the "one copy" pitch, and unlike most unification pitches it is architecturally literal: the engines genuinely share the files.

Two mechanisms make OneLake more than a default folder. **Shortcuts** are virtual references: point a shortcut at data in ADLS Gen2, Amazon S3, Google Cloud Storage, or another Fabric workspace, and it appears inside your lakehouse as if it lived there — queryable by Spark, the SQL endpoint, and Direct Lake — while the bytes stay where they are. Shortcuts are how Fabric answers the multi-cloud and migration questions without a copy job: the S3 bucket from Week 2 can be shortcut into OneLake and joined against native tables today, and physically migrated later, or never. The honest caveat is that a shortcut is a dependency, not a copy: if the source is slow, throttled, or deleted, your "table" inherits that, and egress and cross-cloud read costs do not disappear just because the portal draws one folder tree.

The second mechanism is governance gravity: lineage, sensitivity labels, and access policies applied once instead of per-service — the strongest enterprise argument for Fabric, with concentration as its mirror risk. Open Delta format is the escape hatch; your tables stay readable by Databricks, DuckDB, or anything that speaks Delta, which is more than the old Synapse dedicated pool offered.

![OneLake in the centre holding a lakehouse, a warehouse, and the 9-row fact_trips table as one Delta copy; dashed shortcuts reference ADLS Gen2, S3/GCS, and other workspaces without copying, while the SQL endpoint, a Spark notebook, and Power BI Direct Lake all read the same tables](/static/images/30-day/day-17-onelake.png)

## Lakehouse vs warehouse in Fabric: same storage, different write path

Fabric offers two table stores, and the choice confuses everyone exactly once. Both store Delta tables in OneLake; both are read by Power BI. They differ in **who writes, and with what language**:

| | Lakehouse | Warehouse |
|---|---|---|
| Primary tooling | Spark notebooks, pipelines, dataflows, shortcuts | T-SQL |
| Contents | **Files** (raw, any format) + **Tables** (Delta) | Structured tables only |
| SQL surface | Auto-generated **SQL analytics endpoint**: read-only T-SQL (views allowed, no DML) | Full T-SQL: INSERT, UPDATE, DELETE, CTAS, stored procedures, multi-table transactions |
| Best for | Data engineering, semi-structured data, ML features | SQL-centric teams, warehouse migrations, dimensional models maintained in T-SQL |

The decision rule is one question: *will the people loading this data write Spark or T-SQL?* Spark team, files landing raw, medallion layers refined in notebooks → lakehouse, with analysts reading through the SQL endpoint. T-SQL team porting stored procedures from Synapse dedicated pools or SQL Server, needing transactional DML → warehouse. Many real designs use both — lakehouse for bronze/silver engineering, warehouse for the gold dimensional model — and because both sit on OneLake Delta, that is a modeling choice, not a data-movement project. Cross-item queries can join across them, which is precisely the thing that was painful when the lakehouse lived in Databricks and the warehouse lived in Synapse.

The trap is expecting the lakehouse SQL endpoint to be a warehouse. It is a read path: no INSERT, no UPDATE, writes go through Spark or pipelines, and metadata syncs to the endpoint in the background, so a just-written table can lag a moment before SQL sees it. Teams that discover this mid-migration tend to blame Fabric; the design intent is that the endpoint serves analysts and BI, while engineering writes with Spark. If your analysts need to write SQL that changes data, that is the warehouse's job — pick it on purpose.

## Direct Lake: Power BI without the import copy

Power BI historically forced a choice. **Import** mode copies data into Power BI's in-memory engine: fast queries, stale until the next refresh, and yet another copy of the truth. **DirectQuery** queries the source live on every visual interaction: fresh, but every click is a warehouse query and performance is whatever the source gives you. **Direct Lake** is Fabric's third option: the semantic model reads the Delta Parquet files in OneLake directly — import-class speed because it loads columns into memory on demand, near-live freshness because it is reading the actual lake tables, and no import copy to refresh or reconcile.

This is where one-copy pays its most visible dividend: the pipeline lands Delta tables once, the report reads those tables, and new data appears without a scheduled import — deleting the perennial "dashboard is stale" ticket from the Day 15–16 stack. The limits: it deepens the Fabric commitment, very large models may still prefer import, and lake table design (file sizes, Delta optimization) now shows up in report performance, so Day 16's engineering hygiene matters more, not less.

## Capacity units: one meter for everything

Fabric compute is bought as a **capacity**: a pool of **capacity units (CUs)** that every workload — pipelines, Spark, warehouse queries, Power BI — draws from. SKUs are named for their size: F2 is 2 CUs, F8 is 8, F64 is 64, on up to F2048 and beyond. In East US, pay-as-you-go list pricing is **$0.18 per CU-hour**, billed per second while the capacity runs, and a pay-as-you-go capacity can be **paused**, which stops the compute meter entirely. OneLake storage is billed separately per GB-month — hot tier **$0.026/GB-month** in East US — and keeps billing while capacity is paused, because your data still exists. A one-year reservation cuts the capacity price by roughly 40% (F2 from $262.80 to about $156.33 a month; F64 from $8,409.60 to about $5,002.67), at the cost of committing whether you use it or not.

The shared pool cuts both ways: one number to size and burst headroom shared across workloads, but also contention — a runaway pipeline can throttle the reports executives are reading, and over-consumption is smoothed and throttled by the platform. Sizing Fabric is sizing a shared utility: monitor CU use per workload, schedule around peaks, pause dev capacities at night.

One threshold dominates real buying decisions: **F64**. Below F64, everyone viewing Power BI reports needs a paid Power BI Pro (or Premium Per User) license. At F64 and above, free-license users can view content in the capacity. That single licensing line is why so many Fabric conversations jump straight to an $8,409.60-a-month SKU that the compute workload alone would never justify — the exercise prices this cliff exactly.

![Fabric capacity cost bars to scale: F2 always on $262.80 a month, F8 scheduled ten hours on weekdays $316.80, F8 always on $1,051.20, and F64 always on $8,409.60, the tier where free-license viewers can read Power BI reports](/static/images/30-day/day-17-capacity-cost.png)

## Honest comparison: what Fabric replaces from Days 15–16, and what it doesn't

Against Day 15's ADF + Synapse: Fabric's Data Factory is ADF's direct descendant, and the Fabric Warehouse is where Synapse dedicated SQL pools are headed — Microsoft's investment and migration tooling point that way. Synapse serverless SQL and Spark pools are absorbed by the lakehouse SQL endpoint and Fabric Spark. If your stack was ADF + Synapse + Power BI Premium, Fabric is the same estate with the seams removed; the question is timing, not direction.

Against Day 16's Azure Databricks, the story is competition, not succession. Databricks remains the deeper Spark and ML platform — Unity Catalog, richer cluster control, Iceberg alongside Delta, portability across clouds. Fabric Spark is capable but younger and SaaS-constrained. The pragmatic pattern is often both: Databricks for heavy engineering writing Delta to ADLS, Fabric shortcutting it into OneLake for Direct Lake reporting — possible precisely because Delta is open. Choose Fabric alone when the estate is Microsoft-centric and BI-led; keep Databricks when Spark depth, ML, or portability is the point. What Fabric unambiguously replaces is the *glue*: copy jobs, refresh schedules, and per-service billing reconciliation.

## Day 17 exercise: one table, three engines, zero extra copies (30 minutes)

Save `fabric_local.py` — it simulates OneLake with a single in-memory table, reads it through the three Fabric engines, joins a shortcut, reconciles to $137.50, and prices the capacity model. Stdlib only, no installs:

```python
"""Day 17 exercise: Microsoft Fabric's core claim, run locally.
One copy of the Day 7-16 taxi lake (9 trips, $137.50) lives in a simulated
OneLake. Three engines read that same copy, none of them duplicates it:
  - Lakehouse SQL analytics endpoint: read-only T-SQL-style SELECT
  - Warehouse: full read-write SQL (CTAS a gold table, then query it)
  - Direct Lake / Spark-style read: aggregate the table directly, no import
A shortcut references an external dim_zone table without copying it in.
Finally, Fabric capacity math: $0.18 per capacity-unit hour pay-as-you-go
(East US list), OneLake hot storage $0.026/GB-month billed separately.
Usage: python3 fabric_local.py   (stdlib only, no installs)
"""
import sqlite3

# The 9 silver trips carried through the series: (pickup_date, pu_zone, fare)
TRIPS = [
    ("2026-11-01", 132, 14.50), ("2026-11-01", 132, 21.00),
    ("2026-11-01", 236, 8.00), ("2026-11-01", 132, 11.00),
    ("2026-11-02", 132, 18.50), ("2026-11-02", 170, 27.00),
    ("2026-11-02", 132, 12.00), ("2026-11-03", 132, 16.00),
    ("2026-11-03", 170, 9.50),
]
# "External" data a shortcut would point at (ADLS Gen2 / S3 / another workspace)
EXTERNAL_DIM_ZONE = [(132, "Zone 132"), (170, "Zone 170"), (236, "Zone 236")]

CU_HOUR = 0.18        # $ per capacity-unit hour, pay-as-you-go, East US list
ONELAKE_HOT_GB = 0.026  # $ per GB-month, OneLake hot tier, East US list


def main() -> None:
    # --- OneLake: ONE physical copy of the Delta-style table ---
    lake = sqlite3.connect(":memory:")
    lake.execute("CREATE TABLE fact_trips (pickup_date TEXT, pu_zone INT, fare_usd REAL)")
    lake.executemany("INSERT INTO fact_trips VALUES (?, ?, ?)", TRIPS)
    copies = 1
    print(f"OneLake: 1 table (fact_trips), {len(TRIPS)} rows, {copies} physical copy")

    # --- Engine 1: lakehouse SQL analytics endpoint (read-only SELECT) ---
    rows = lake.execute(
        "SELECT pickup_date, count(*), sum(fare_usd) FROM fact_trips "
        "GROUP BY pickup_date ORDER BY pickup_date").fetchall()
    print("\nLakehouse SQL endpoint (read-only T-SQL over the Delta table):")
    for date, trips, revenue in rows:
        print(f"  {date}: {trips} trips, ${revenue:.2f}")
    endpoint_total = sum(r[2] for r in rows)
    print(f"  Endpoint total: ${endpoint_total:.2f}")

    # --- Engine 2: warehouse (read-write: CTAS gold, then query it) ---
    lake.execute(
        "CREATE TABLE gold_daily_revenue AS "
        "SELECT pickup_date, sum(fare_usd) AS revenue FROM fact_trips GROUP BY pickup_date")
    wh_total = lake.execute("SELECT sum(revenue) FROM gold_daily_revenue").fetchone()[0]
    print("\nWarehouse (full T-SQL: CREATE TABLE AS SELECT, then read it back):")
    print(f"  gold_daily_revenue total: ${wh_total:.2f}  (same OneLake data, write path differs)")

    # --- Engine 3: Direct Lake / Spark-style direct read, no import copy ---
    direct_total = sum(fare for _, _, fare in TRIPS)  # reads the table as-is
    print("\nDirect Lake / Spark read (no import, no DirectQuery round-trip):")
    print(f"  Direct total: ${direct_total:.2f}; physical copies still {copies} "
          f"(an import model would have made copy #{copies + 1})")

    # --- Shortcut: reference external dim_zone, join without copying it in ---
    lake.execute("CREATE TEMP TABLE shortcut_dim_zone (zone_id INT, zone_name TEXT)")
    lake.executemany("INSERT INTO shortcut_dim_zone VALUES (?, ?)", EXTERNAL_DIM_ZONE)
    print("\nShortcut to external dim_zone (referenced, not copied into OneLake):")
    for name, trips, revenue in lake.execute(
            "SELECT d.zone_name, count(*), sum(f.fare_usd) FROM fact_trips f "
            "JOIN shortcut_dim_zone d ON f.pu_zone = d.zone_id "
            "GROUP BY d.zone_name ORDER BY sum(f.fare_usd) DESC"):
        print(f"  {name}: {trips} trips, ${revenue:.2f}")
    print(f"  Physical copies of fact_trips after 3 engines + 1 shortcut: {copies}")

    assert round(endpoint_total, 2) == round(wh_total, 2) == round(direct_total, 2) == 137.50
    print("\nReconciled: endpoint == warehouse == Direct Lake == $137.50, one copy")

    # --- Capacity math: rent CUs by the hour, pause to stop the meter ---
    print("\nFabric capacity, pay-as-you-go at $0.18/CU-hour (East US list):")
    for sku, cus in [("F2", 2), ("F8", 8), ("F64", 64)]:
        print(f"  {sku} always on: {cus} CU x $0.18 x 730h = ${cus * CU_HOUR * 730:,.2f}/month")
    f8_scheduled = 8 * CU_HOUR * 10 * 22  # F8, 10 hrs/day, 22 weekdays, paused otherwise
    print(f"  F8 scheduled (10h x 22 weekdays, paused nights/weekends): ${f8_scheduled:,.2f}/month")
    print(f"  OneLake hot storage, 1 TB: 1024 GB x $0.026 = ${1024 * ONELAKE_HOT_GB:,.2f}/month "
          "(billed even while capacity is paused)")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python3 fabric_local.py
OneLake: 1 table (fact_trips), 9 rows, 1 physical copy

Lakehouse SQL endpoint (read-only T-SQL over the Delta table):
  2026-11-01: 4 trips, $54.50
  2026-11-02: 3 trips, $57.50
  2026-11-03: 2 trips, $25.50
  Endpoint total: $137.50

Warehouse (full T-SQL: CREATE TABLE AS SELECT, then read it back):
  gold_daily_revenue total: $137.50  (same OneLake data, write path differs)

Direct Lake / Spark read (no import, no DirectQuery round-trip):
  Direct total: $137.50; physical copies still 1 (an import model would have made copy #2)

Shortcut to external dim_zone (referenced, not copied into OneLake):
  Zone 132: 6 trips, $93.00
  Zone 170: 2 trips, $36.50
  Zone 236: 1 trips, $8.00
  Physical copies of fact_trips after 3 engines + 1 shortcut: 1

Reconciled: endpoint == warehouse == Direct Lake == $137.50, one copy

Fabric capacity, pay-as-you-go at $0.18/CU-hour (East US list):
  F2 always on: 2 CU x $0.18 x 730h = $262.80/month
  F8 always on: 8 CU x $0.18 x 730h = $1,051.20/month
  F64 always on: 64 CU x $0.18 x 730h = $8,409.60/month
  F8 scheduled (10h x 22 weekdays, paused nights/weekends): $316.80/month
  OneLake hot storage, 1 TB: 1024 GB x $0.026 = $26.62/month (billed even while capacity is paused)
```

## Read the output

- **Three engines, one total, one copy.** The SQL endpoint, the warehouse CTAS, and the Direct Lake read all answer $137.50 — $54.50 / $57.50 / $25.50 by date — while the physical copy count never leaves 1. That is the entire Fabric thesis in one assertion. In the Day 15–16 stack, those three answers would have come from up to three copies (ADLS lake, Synapse pool, Power BI import) with three refresh schedules to keep them agreeing.
- **The write path is the only real difference.** The endpoint only SELECTs; the warehouse CREATE TABLE AS SELECTs. Same storage underneath, different verbs allowed. When someone asks "lakehouse or warehouse?", answer with who writes and in what language, not with where the data lives — in Fabric it lives in OneLake either way.
- **The shortcut joined without landing.** Zone revenue — $93.00 / $36.50 / $8.00, the same split Day 10's warehouse produced — came from a referenced external table. Nothing was copied in. Remember the flip side before shortcutting production S3: you have referenced its availability and its egress bill, too.
- **Pausing is the discount nobody models.** An F8 always on is $1,051.20 a month; the same F8 scheduled ten hours on weekdays and paused otherwise is $316.80 — cheaper than the always-on F8 by a factor of three, for four times an F2's capacity when it matters. Dev and test capacities that pause at night are the easiest money in Fabric.
- **F64 is a licensing cliff, not a compute size.** $8,409.60 a month always-on (about $5,002.67 reserved) buys free-license report viewing. Price the alternative honestly: F8 plus Pro licenses for your viewers is often thousands cheaper until viewer count grows. And storage is the small line — 1 TB of OneLake hot is $26.62 a month, billed even while paused, so "pause everything" never quite reaches zero.

Stretch goal: add a second simulated workspace that shortcuts `fact_trips` instead of copying it, run the endpoint query from there, and confirm the copy count is still 1. Then price a month where the F8 runs 24 hours on month-end close days only, and find the viewer count at which F64 beats F8 plus per-user licenses at your organization's license price.

## Checks before you call it unified

- **Count the copies.** For every table, name its one physical home and list what reads it. If a pipeline copies lakehouse data into the warehouse "for Power BI," Direct Lake probably made that copy unnecessary — delete the job, keep the reconciliation.
- **Pick the store by write path.** Spark writers → lakehouse; T-SQL DML and stored procedures → warehouse. Discovering the SQL endpoint is read-only during a migration is a planning failure, not a platform bug.
- **Treat shortcuts as dependencies.** A shortcut inherits the source's availability, latency, and egress cost. Shortcut for migration and federation; land a real copy for anything with an SLA you own.
- **Size the pool, then watch contention.** One capacity means pipelines and reports share fate. Monitor CU consumption by workload, schedule heavy jobs off-peak, and pause non-production capacities on a timer.
- **Price F64 as licensing, not compute.** Compare it against a smaller capacity plus viewer licenses at your real viewer count, and re-run that math as the audience grows — the cliff is where Fabric budgets quietly triple.

Tomorrow, Day 18: GCP BigQuery — the serverless warehouse, slots vs on-demand pricing, and partitioning/clustering on the same lake.
