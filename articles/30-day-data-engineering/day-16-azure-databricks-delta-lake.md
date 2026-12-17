---
title: Azure Databricks + Delta Lake — Notebooks, Jobs, and the Transaction Log (Day 16 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-17
summary: Day 16 stays on Azure and swaps the warehouse for a lakehouse. Azure Databricks runs Spark in notebooks and scheduled jobs, and Delta Lake turns plain Parquet files in ADLS Gen2 into a table with ACID transactions, MERGE upserts, schema enforcement, and time travel — all from one idea, an append-only transaction log next to immutable data files. The exercise simulates that log on the 9-trip lake, dedupes a redelivery with a MERGE, and reconciles to $137.50.
slug: day-16-azure-databricks-delta-lake
tags: ["Data Engineering", "Azure Databricks", "Delta Lake", "Apache Spark", "Lakehouse", "Learning"]
---

# Azure Databricks + Delta Lake — Notebooks, Jobs, and the Transaction Log (Day 16 of 30)

*This is Day 16 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 15 was Azure Data Factory moving data and Synapse warehousing it: pipelines plus a dedicated SQL pool, the classic Azure shape. Today is the other Azure shape, and the one most data teams actually standardize on: Azure Databricks running Spark directly on the lake, with Delta Lake giving the files in ADLS Gen2 the manners of a database table. The lesson in one sentence: a Delta table is just Parquet files plus a transaction log, and that log is what buys you updates, deletes, and history on object storage that natively supports none of them.*

![Stacked immutable data files beside a versioned transaction log, with a dashed arc travelling back to an earlier version and a delta triangle](/static/images/30-day/day-16-hero.png)

## What Azure Databricks is: a workspace wrapped around Spark

Azure Databricks is a managed Spark platform that lives inside your Azure subscription. The unit you log into is a **workspace**: notebooks, jobs, clusters, SQL warehouses, and a catalog of tables, all behind Azure identity. Databricks runs the control plane — the web UI, the job scheduler, cluster management — while the data plane, the actual Spark clusters, runs as Azure VMs in your subscription, reading and writing your ADLS Gen2 storage. That split matters for governance: your data never has to leave your storage account for Databricks to compute on it.

Two layers sit on top of the workspace. **Unity Catalog** is the governance layer: tables, views, and volumes registered in a three-level namespace (`catalog.schema.table`), with permissions, lineage, and audit logs attached to the catalog rather than to individual clusters. **Delta Lake** is the storage layer: the table format those catalog tables are stored in. Day 26 covers governance properly; today is about compute shapes and the table format, because those two decide your bill and your correctness.

If Day 11's EMR was "Spark, rented by the cluster, bring your own everything else," Databricks is "Spark with the platform included": a notebook UI, a scheduler, a catalog, SQL endpoints for BI tools, and Delta as the default table format. You pay for that inclusion per DBU, which the pricing section takes apart honestly.

## Compute: notebooks explore, jobs produce, serverless removes the knob

Databricks compute comes in shapes that map to how the work runs, and picking the wrong shape is the most common way to overpay:

- **All-purpose clusters** are long-lived, shared, interactive clusters behind notebooks. A data engineer explores, a data scientist trains, both attach to the same cluster. They are billed at the highest classic DBU rate, and they bill while idle until auto-termination kills them. Exploration only.
- **Job clusters** are ephemeral: created when a scheduled job starts, terminated when it ends. Same Spark, lower DBU rate, no idle tail. Production pipelines belong here.
- **Serverless compute** removes the cluster entirely. Databricks provisions and scales the compute; you submit a notebook, job, or SQL query and pay a DBU rate that already includes the machines. No VM sizing, no idle billing, faster starts — at a per-DBU premium over classic job compute.
- **SQL warehouses** are the endpoint BI tools connect to: a Spark SQL engine sized for dashboard concurrency, classic or serverless.

The notebook-versus-job distinction is a workflow rule, not a file format. A **notebook** is an interactive document — code cells, markdown, charts — perfect for exploration and terrible as a production artifact: state lives in cells run out of order, parameters are edited by hand, and "it worked on my cluster" is not a deployment. A **job** (Lakeflow Jobs, the workflows service) is the production wrapper: one or more tasks — notebooks, Python files, SQL, dbt — arranged as a DAG with schedules, retries, parameters, and alerts, running on job or serverless compute. The healthy pattern is to develop in a notebook, then promote the same code into a job on ephemeral compute; the unhealthy one is a scheduled notebook attached to an all-purpose cluster that someone left running. The cost model below prices exactly that difference.

## Delta Lake: Parquet files plus a log that makes them a table

Day 5's plain Parquet lake had a silent problem. Object storage gives you immutable files and no transactions, so every hard operation was your problem: a job that died halfway left half-written files readers could see; an update meant rewriting files and hoping no reader caught the table mid-swap; a redelivered batch appended duplicates; "what did this table look like yesterday?" was unanswerable. Delta Lake fixes all four with one mechanism.

A Delta table is a folder in ADLS Gen2 containing Parquet data files and a `_delta_log` directory. Every write — append, update, delete, merge, schema change — is a **commit**: the writer writes any new data files first, then appends one JSON file to the log (`00000000000000000001.json` for version 1) listing actions: `add` this file, `remove` that file, `metaData` with the schema, the operation performed. The current table is defined by replaying the log: files added minus files removed. Data files are never modified in place; an update writes a corrected copy of the affected file and logs a remove of the old one and an add of the new one — copy-on-write.

That design buys the database properties the lake was missing:

- **ACID transactions.** A commit either lands in the log or it doesn't. Readers always see a complete version — never a half-finished write — because uncommitted files sitting in storage are invisible until a log entry references them. Concurrent writers are checked against the log at commit time, so two jobs updating the same table conflict loudly instead of silently corrupting each other.
- **MERGE / upsert.** `MERGE INTO` matches a source batch against the target on a key and applies per-row rules: update when matched, insert when not, delete when matched and flagged. This is the idempotency primitive Day 6 and Day 13 kept asking for: redeliver a batch, merge on the natural key, and duplicates collapse instead of double-counting.
- **Time travel.** Every version stays readable as long as its files are retained: `SELECT ... FROM trips VERSION AS OF 0` replays the log to that commit, and `TIMESTAMP AS OF` does the same by clock. Audits, debugging a bad load, and reproducing yesterday's dashboard stop being archaeology.
- **Schema enforcement and evolution.** Writes that don't match the table schema — wrong types, missing columns — are rejected at commit instead of poisoning downstream readers. When the schema legitimately grows, evolution is an explicit, logged metadata change: add a column, old files stay untouched, old rows read the new column as NULL.

Two maintenance operations complete the picture. **OPTIMIZE** compacts many small files into fewer large ones (streaming and frequent merges create small-file sprawl, and every file is overhead at read time), optionally clustering rows so filters skip more data. **VACUUM** physically deletes files the log no longer references, past a retention window — which is also the moment time travel to versions needing those files stops working. Retention is a policy decision, not a default to sleepwalk into.

In Databricks SQL, the whole day's vocabulary is four statements (shown, not run — the exercise simulates the protocol locally):

```sql
CREATE TABLE silver.trips USING DELTA AS SELECT ...;

MERGE INTO silver.trips AS t
USING staging.redelivery AS s
ON t.trip_id = s.trip_id
WHEN MATCHED AND t.fare_usd <> s.fare_usd THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;

SELECT sum(fare_usd) FROM silver.trips VERSION AS OF 0;  -- time travel
ALTER TABLE silver.trips ADD COLUMN tip_usd DOUBLE;       -- schema evolution
```

![Three Delta versions: version 0 loads three partition files totalling $147.50 with one wrong fare, version 1 MERGE rewrites only the 2026-11-03 file to reach $137.50, and version 2 adds a tip_usd column as metadata only, with a time-travel arc back to version 0](/static/images/30-day/day-16-delta-log.png)

## How this compares: EMR, plain Parquet, and Day 15's Synapse

Against **EMR + Spark (Day 11)**, the engine is the same Spark and the shuffle-and-skew physics are identical. The difference is everything around the engine: EMR rents you clusters and leaves catalog, scheduling, notebooks, and table format to you (Glue Catalog, Step Functions or MWAA from Day 13, Iceberg or Delta if you add it). Databricks bundles those into the workspace and charges DBUs for the bundle. Teams pick EMR for AWS-native estates and fine-grained cost control, Databricks for a platform that arrives assembled — and Delta itself is open-source, so the table format is portable even if the platform isn't.

Against the **plain Parquet lake (Day 5)**, Delta is strictly Parquet plus the log. You keep columnar compression, partition pruning, and cheap object storage; you gain transactions, upserts, deletes, schema checks, and history. The cost is the log itself and the maintenance discipline — compaction, vacuum, retention — that a folder of files never asked for. A write-once, read-many archive doesn't need Delta. Any table that gets corrected, redelivered, or deleted from does, which in practice is every silver and gold table.

Against **Day 15's ADF + Synapse**, the split is orchestration-plus-warehouse versus lakehouse. ADF moves data between systems and Synapse dedicated pools warehouse it in proprietary storage; Databricks computes on the lake in open formats and serves SQL from the same tables the pipelines write. The medallion layers from Day 3 — bronze, silver, gold — map directly onto Delta tables, and one copy of the data serves ETL, notebooks, and dashboards instead of a lake copy plus a warehouse copy. That single-copy argument, more than any benchmark, is why the lakehouse won the argument in most Azure estates.

| | Plain Parquet lake (Day 5) | Delta Lake on Databricks | Synapse dedicated pool (Day 15) |
|---|---|---|---|
| Storage | ADLS Gen2 / S3 files | ADLS Gen2 files + `_delta_log` | Proprietary warehouse storage |
| Updates / deletes | Rewrite files by hand | `UPDATE`, `DELETE`, `MERGE` | Full SQL DML |
| Transactions | None — readers see partial writes | ACID per commit | ACID |
| History | Gone once overwritten | Time travel by version/timestamp | Restore points, not table versions |
| Schema | Whatever the writer wrote | Enforced; evolution is logged | Enforced |
| Compute | Bring your own engine | Spark jobs, notebooks, SQL warehouses | MPP SQL pool |
| Pick it when | Write-once archives | Pipelines + BI on one copy of data | Warehouse-shaped SQL estate |

## Pricing: the DBU model, honestly

Databricks bills in **DBUs** (Databricks Units), a unit of processing capability metered per second, and the rate per DBU-hour depends on the compute shape. On the Premium tier in East US, Microsoft's Azure pricing page lists Jobs Compute at **$0.30/DBU-hour**, All-Purpose Compute at **$0.55/DBU-hour**, Automated Serverless Compute (serverless jobs) at **$0.45/DBU-hour**, Interactive Serverless Compute (serverless notebooks) at **$0.95/DBU-hour**, and Serverless SQL at **$0.70/DBU-hour**. The honest catch is in the fine print: classic compute (Jobs, All-Purpose) bills the Azure VMs **separately** on top of DBUs, while serverless rates include the compute. Comparing $0.30 against $0.45 without the VM line is how estimates go wrong.

The exercise prices one concrete job — a cluster consuming 10 DBU/hour, running 30 minutes a day, 30 days a month. Jobs Compute DBUs cost $45.00/month plus VM charges; the same work on Automated Serverless costs $67.50/month all-in; the same work mistakenly scheduled on an All-Purpose cluster costs $82.50/month plus VMs, paying the interactive rate for a batch job. And the classic Databricks bill-shock: that All-Purpose cluster left running around the clock burns $132.00 a day in DBUs alone, before a single VM charge. Auto-termination on all-purpose clusters and ephemeral job compute for anything scheduled are not optimizations; they are the difference between a platform bill and a platform incident.

Serverless deserves a fair sentence too: its DBU rate is higher, but it deletes idle time, cluster startup waits, and VM management, and a job that runs 30 minutes a day has 23.5 hours of nothing to pay for. Whether serverless wins depends on your actual DBU consumption and VM prices in your region — measure a real job both ways instead of trusting the rate card, including this one.

![Monthly cost of the same job at three DBU rates: Jobs Compute $45.00 plus VM charges, Automated Serverless $67.50 all-in, All-Purpose $82.50 plus VMs, with the idle all-purpose cluster trap at $132.00 per day in DBUs alone](/static/images/30-day/day-16-cost.png)

## The exercise: run the Delta protocol on the 9-trip lake

`delta_local.py` simulates the protocol with the Python standard library — no Spark, no Azure account. It loads the series' 9 silver trips as three partition files (one per pickup date) at version 0, with one fare deliberately wrong: trip 9 lands at $19.50 instead of $9.50, so the table totals $147.50. The source then redelivers 4 rows — 3 unchanged duplicates plus trip 9 corrected — and a MERGE on `trip_id` applies it. A schema-violating write is rejected, a `tip_usd` column is added by evolution, and time travel reads version 0 back. The script asserts the final state: 9 rows, $137.50.

```
Version 0 (CREATE + initial load): 9 rows, total $147.50, files ['part-2026-11-01-a.parquet', 'part-2026-11-02-a.parquet', 'part-2026-11-03-a.parquet']
  trip 9 fare landed as $19.50 -- $10.00 too high

Naive append of the redelivery would give 13 rows, $206.00 (duplicates counted, error kept)

Version 1 (MERGE redelivery of 4 rows): 1 updated, 0 inserted, 3 unchanged duplicates ignored
  now 9 rows, total $137.50, files ['part-2026-11-01-a.parquet', 'part-2026-11-02-a.parquet', 'part-2026-11-03-b.parquet']
  only the 2026-11-03 file was rewritten (-a removed, -b added);
  the other two files were not touched

Time travel: VERSION AS OF 0 -> 9 rows, $147.50 (the pre-correction state)
Time travel: VERSION AS OF 1 -> 9 rows, $137.50 (the corrected state)

Schema enforcement, append fare_usd='free': rejected: fare_usd='free' is not a number; still at version 1
Schema evolution: version 2 adds tip_usd (metadata only, no files rewritten); old rows read tip_usd as NULL
  total after evolution: $137.50 across 9 rows

The transaction log (_delta_log), one JSON file per version:
  00000000000000000000.json: [{'metaData': {'schema': ['trip_id', 'pickup_date', 'pu_zone', 'fare_usd']}}, {'add': 'part-2026-11-01-a.parquet', 'rows': 4}, {'add': 'part-2026-11-02-a.parquet', 'rows': 3}, {'add': 'part-2026-11-03-a.parquet', 'rows': 2}]
  00000000000000000001.json: [{'operation': 'MERGE', 'updated': 1, 'inserted': 0, 'unchanged': 3}, {'remove': 'part-2026-11-03-a.parquet'}, {'add': 'part-2026-11-03-b.parquet', 'rows': 2}]
  00000000000000000002.json: [{'metaData': {'schema': ['trip_id', 'pickup_date', 'pu_zone', 'fare_usd', 'tip_usd']}, 'note': 'added column tip_usd'}]

Cost model: 10 DBU/hour x 0.5 h/day x 30 days, Premium East US list rates:
  Jobs Compute (classic): $0.30/DBU-hour -> $45.00/month + VM charges
  All-Purpose (classic): $0.55/DBU-hour -> $82.50/month + VM charges
  Automated Serverless (jobs): $0.45/DBU-hour -> $67.50/month (compute included)
  Trap: the same All-Purpose cluster left on 24 h/day burns $132.00/day in DBUs alone, before VM charges

Checks passed: 9 rows, $137.50 current, $147.50 at version 0.
```

## Read the output

- **The MERGE made redelivery boring.** Appending the redelivered batch the Day 5 way gives 13 rows and $206.00 — duplicates counted, error kept. Merging on `trip_id` gives 9 rows and $137.50: 1 row updated, 0 inserted, 3 duplicates recognized and ignored. This is Day 13's idempotent-rerun lesson enforced by the table format instead of by pipeline discipline alone.
- **Only one file was rewritten.** The correction touched the 2026-11-03 partition, so version 1's log removes `part-2026-11-03-a` and adds `part-2026-11-03-b`; the other two files never moved. Copy-on-write means update cost scales with the files containing changed rows, not the table — and also means a merge that touches every file rewrites the table, which is why merge keys and partitioning are designed together.
- **History survived the fix.** Time travel to version 0 still answers $147.50, the pre-correction state, because the removed file still exists in storage and the log remembers it. When finance asks why yesterday's dashboard said $147.50, you can show them yesterday's table instead of reconstructing it. That ability ends at VACUUM, so retention is set deliberately.
- **The schema defended itself, then grew on purpose.** A string fare was rejected with no version committed — bad data failed at the writer, not at the dashboard. Adding `tip_usd` was a metadata-only version 2: no files rewritten, old rows reading NULL, total unchanged at $137.50. Enforcement without evolution would be a straitjacket; evolution without enforcement is Day 5's schema drift. Delta's answer is both, each one logged.
- **The rate card punishes the wrong compute shape.** The same 30-minute job is $45.00/month in Jobs DBUs, $67.50 serverless all-in, or $82.50 in All-Purpose DBUs — and $132.00 a day if that interactive cluster never turns off. Notebooks explore, jobs produce, and auto-termination is a cost feature.

## Checks before you call it a lakehouse

- **Merge on a real key.** Every silver table needs a natural key and a MERGE (or equivalent upsert) for redeliveries and corrections. If a source can't give you a stable key, dedupe is guesswork — say so in the design, not after the double-count.
- **Schedule jobs, not notebooks.** Production work runs as jobs on ephemeral job or serverless compute, with retries and alerts. All-purpose clusters get auto-termination, always, no exceptions for "just this week."
- **Set retention before you need history.** Decide how far back time travel must reach, set the retention window to match, and vacuum on a schedule. Discovering the window was shorter than the audit question is a bad day.
- **Compact on a cadence.** Frequent merges and streaming writes sprawl small files; schedule OPTIMIZE so read performance doesn't decay quietly between incidents.
- **Price the whole shape.** DBU rate, VM charges for classic compute, idle time, and storage — in your region, from a measured job. The rate card alone, including the one in this article, is an estimate with good manners.

Tomorrow, Day 17: Microsoft Fabric — OneLake, lakehouse versus warehouse, and Microsoft's pitch for unifying everything Days 15 and 16 kept separate.
