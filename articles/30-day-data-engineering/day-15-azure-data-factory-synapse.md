---
title: Azure Data Factory + Synapse — Pipelines, Integration Runtimes, and Two SQL Pools (Day 15 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-16
summary: Week 3 opens on Azure. Day 15 rebuilds the taxi lake with Azure Data Factory — linked services, datasets, Copy and mapping data flow activities running on integration runtimes, including the self-hosted one that reaches on-premises data — and lands gold in Azure Synapse, where a dedicated SQL pool (60 distributions, DWU billing, pausable) and a serverless SQL pool ($5 per TB processed) split the warehouse job the way Redshift and Athena did in Week 2. The exercise runs the pipeline locally, reconciles $137.50, and prices a daily pipeline at $21.59 a month against an $876 always-on pool.
slug: day-15-azure-data-factory-synapse
tags: ["Data Engineering", "Azure Data Factory", "Azure Synapse", "ETL", "Learning"]
---

# Azure Data Factory + Synapse — Pipelines, Integration Runtimes, and Two SQL Pools (Day 15 of 30)

*This is Day 15 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 14 closed Week 2 with the end-to-end AWS project: S3 to Glue to Athena and Redshift, orchestrated by a Step Functions state machine. Week 3 takes the same 9-trip, $137.50 taxi lake to Azure and GCP, because the fastest way to learn a second cloud is to rebuild something you already understand and watch which ideas survive the move. Today is Azure's pair: Data Factory, which merges the jobs Glue and Step Functions split between them, and Synapse, which puts Redshift's and Athena's jobs in one workspace. The Azure lesson in one sentence: everything is metered separately, and the meters reward pipelines that run briefly and pools that pause.*

![Glowing pipeline streams flow from source nodes into a grid of sixty distributions, three of them lit — one hot amber, two blue](/static/images/30-day/day-15-hero.png)

## Data Factory's mental model: linked services, datasets, activities

Azure Data Factory (ADF) is Microsoft's managed data integration service, and its vocabulary maps cleanly onto Week 2 if you let it. Four concepts carry the whole product:

- **Linked service** — a named connection to a store: ADLS Gen2, Azure SQL, an on-premises SQL Server, an SFTP server. It holds the endpoint and the credential reference (ideally a Key Vault secret or managed identity, never a pasted password). This is Glue's connection plus IAM role, as a first-class object.
- **Dataset** — a named, parameterized view of data inside a linked service: this folder of Parquet files, that table, with a schema. Datasets are what activities read and write; the same linked service can back a hundred datasets.
- **Activity** — one step of work. The ones that matter: **Copy** (move data store to store, with format conversion), **Mapping Data Flow** (transform, visually), **Lookup** and **Get Metadata** (read a watermark, check a file landed), **Stored Procedure** and other external activities (dispatch work to Databricks, HDInsight, a database), and control activities — **ForEach**, **If Condition**, **Execute Pipeline**, **Web**.
- **Pipeline** — a graph of activities with dependencies (on success, on failure, on completion — Day 13's failure arrows, built in), parameters, and variables. A **trigger** starts it: on a schedule, on a tumbling window (fixed, non-overlapping time slices with retry and backfill semantics — Airflow's data intervals, in Azure dress), or on a storage event.

The honest comparison with Week 2: Step Functions orchestrates and nothing else — every Task is some other service doing the work. ADF orchestrates *and* moves *and* transforms, with Copy and data flows as native activities and scheduling built in rather than bolted on via EventBridge. The trade is authoring style. Step Functions is JSON you review in a pull request; ADF pipelines are JSON too (everything in ADF is JSON underneath), but the intended experience is a visual canvas, and visual diffs in git are exactly as painful as you would expect. Teams coming from SSIS feel at home immediately. Teams coming from code feel the canvas fighting them within a week. Both reactions are correct; pick based on who maintains the pipelines at 2 a.m.

## Integration runtimes: where the work actually runs

An **integration runtime (IR)** is the compute that executes activities, and ADF has three kinds. Choosing between them is the decision newcomers miss, because the default hides it:

- **Azure IR** — serverless compute in Azure, spun up per activity, billed by the minute. The default for cloud-to-cloud work. It cannot see your on-premises network or your private VNets.
- **Azure Managed VNet IR** — the same idea inside a Microsoft-managed virtual network, so Copy can reach private endpoints. The trap is in the pricing table below: pipeline and external activities on a managed VNet IR bill at a flat **$1/hour** while they run, against $0.005/hour and $0.00025/hour on the plain Azure IR. Identical work, up to two hundred times the meter. Private networking is sometimes mandatory; just never enable it by accident.
- **Self-hosted IR** — an agent you install on a VM inside your own network, on-premises or in a VNet. It polls ADF over an outbound connection — no inbound ports opened — and executes Copy and pipeline activities next to the data. This is how ADF reaches the SQL Server in the basement. The meters get cheaper (Copy is a flat $0.10/hour instead of per-DIU; the exercise prices the difference) because the compute is yours: your VM, your patching, your high-availability pair. There is also an Azure-SSIS IR that runs legacy SSIS packages lift-and-shift, which tells you exactly which customers ADF was built to migrate.

The design rule: the IR determines what the pipeline can reach and which meter runs. A pipeline that copies from on-premises SQL to ADLS Gen2 *must* run its Copy on a self-hosted IR; everything downstream can run on the Azure IR. Mixing runtimes inside one pipeline is normal, and the activity's IR is a property you set deliberately, not a default you inherit.

## Mapping data flows: Spark, drawn instead of written

A mapping data flow is a visual transformation — source, filter, aggregate, join, derived column, sink — that ADF compiles to a Spark job and runs on a managed cluster. No code, data preview at every step, schema drift handling built in. It is Glue's visual editor taken further, and for the cleanse-and-dedupe step in today's exercise it is genuinely the fastest path from bronze to silver.

Three honest caveats. First, the cluster floor: the smallest data flow cluster is **8 vCores**, billed per vCore-hour prorated by the minute, so a 15-minute transform of a tiny table still rents 2 vCore-hours. Second, the debug cluster: while you author, ADF keeps a warm cluster for data previews with a time-to-live you set — forget it, and the preview cluster bills quietly in the background. It is the single most common surprise on an ADF invoice. Third, expressiveness: data flow expressions cover a lot, but the moment a transform needs real logic — a tricky window function, a custom parser — code-first Spark (Glue on AWS, Databricks tomorrow) wins, and the visual graph becomes the thing you fight. Data flows are for the 80% of transforms that are joins, filters, and aggregations. Know where your pipeline sits before choosing.

![Sources feed an Azure Data Factory pipeline — Lookup, Copy, mapping data flow, stored procedure — which loads gold into a Synapse dedicated SQL pool, with a serverless SQL pool beside it for lake queries and a self-hosted integration runtime reaching on-premises SQL Server](/static/images/30-day/day-15-pipeline-architecture.png)

## Synapse: one workspace, two SQL engines

Azure Synapse Analytics is a workspace that bundles the ADF pipeline engine, Spark pools, and two SQL engines — the pitch being that integration, lakehouse, and warehouse stop being separate products. (Microsoft's newer unified pitch is Fabric, Day 17; Synapse is the incumbent most Azure shops actually run, which is why it gets today.) The two SQL engines split exactly the way Week 2 split:

**Dedicated SQL pool** is the warehouse: a massively parallel processing engine, descendant of SQL Server's parallel data warehouse, where tables are spread across exactly **60 distributions**. Day 10's distribution styles reappear with new names — **HASH** on a column (Redshift's `DISTKEY`: same value, same distribution, co-located joins, skew if the key is skewed), **ROUND_ROBIN** (`EVEN`: balanced, joins shuffle), and **REPLICATE** (`ALL`: full copy everywhere, for small dimensions). The default index is a clustered columnstore index, loads land via `COPY INTO` from ADLS Gen2 (Redshift's `COPY`, same idea), and capacity is sized in Data Warehouse Units — DW100c up to DW30000c — scaling up for month-end and, critically, **pausing** when nobody is querying. Paused, compute billing stops and only storage remains. Concurrency is governed by resource classes rather than Redshift's workload management queues, but the job is the same: protect the dashboard users from the one analyst's full-table scan.

**Serverless SQL pool** is Athena with a T-SQL accent: no load, no idle cost, `OPENROWSET` over Parquet, CSV, or Delta files in ADLS Gen2, external tables if you want them to look permanent, and CETAS to materialize results back to the lake — Day 9's CTAS pattern. It bills **$5 per TB of data processed**, with a 10 MB minimum per query — the same headline rate as Athena's $5 per TB scanned, which is not a coincidence. Both vendors priced the lake-query engine identically; the differences are dialect, ecosystem, and what else lives in the workspace.

| | Synapse dedicated pool | Synapse serverless pool | Week 2 equivalent |
|---|---|---|---|
| Model | Loaded MPP warehouse, 60 distributions | T-SQL over lake files in place | Redshift / Athena |
| Layout choice | HASH / ROUND_ROBIN / REPLICATE + columnstore | Partition folders in ADLS Gen2 | DISTKEY/EVEN/ALL + SORTKEY |
| Load path | `COPY INTO` from the lake | None — query where it lies | `COPY` / none |
| Billing shape | Per DWU-hour while running; pausable | $5/TB processed, 10 MB minimum | RPU-hours / $5 per TB scanned |
| Idle cost | Full rate unless paused | $0 | $0 serverless compute |
| Pick it when | Repeated BI, concurrency, predictable latency | Exploration, occasional questions | Same rule as Day 10 |

## The pricing, honestly: four ADF meters and a pausable warehouse

ADF has no monthly fee and no idle floor; it has meters, and the bill is their sum. At Microsoft list prices (USD, region-dependent — check your region in the pricing calculator): **orchestration** is $1 per 1,000 activity runs on the Azure IR ($1.50 on a self-hosted IR) — trigger and debug runs count too. **Data movement** (Copy) is $0.25 per DIU-hour, a DIU being ADF's unit of copy throughput; you can let ADF choose the DIU count or pin it, and pinning is how you stop a default from quietly buying throughput you do not need. **Pipeline activities** like Lookup bill $0.005/hour and **external activities** $0.00025/hour — effectively free, until the managed VNet IR turns both into $1/hour. **Mapping data flows** bill $0.274 per vCore-hour (General Purpose) with that 8-vCore floor.

The exercise prices a concrete daily pipeline — 5 activities, a 4-DIU 10-minute Copy, a 15-minute data flow, 30 runs a month — at **$21.59/month**, and the split is the lesson: orchestration is $0.15, Copy is $5.00, and the data flow is $16.44, three-quarters of the bill. ADF pipelines are cheap; ADF *transform compute* is the bill, exactly as Glue DPU-hours were the bill in Week 2. The same Copy on a self-hosted IR meters at $0.50 for the month — ten times cheaper on paper, because you are donating the VM.

Synapse dedicated is the opposite shape: a standing rent. DW100c, the smallest pool, lists at **$876/month** always-on (about $1.20/hour; some regions price it higher) plus storage at **$23 per TB-month**. Left running for a dashboard nobody opens on weekends, that is real money for idle distributions. Paused outside business hours — 8 hours × 22 days, plus 1 TB of storage — the same pool is **$234.20/month**. Pausing is not an optimization in Synapse; it is the difference between the product making sense and not, and it should be automated by the same ADF pipeline that loads the pool: resume, load, reconcile, pause. Against serverless at $5/TB, the break-even is **175.2 TB processed a month** versus always-on DW100c, and **46.8 TB** versus the paused pool — Day 10's Athena-versus-Redshift arithmetic, landing in the same place, because the underlying trade never changed: per-query pricing wins until the queries repeat enough to rent the warehouse.

![Monthly cost compared: the exercise's daily ADF pipeline at $21.59, serverless SQL processing 10 TB at $50, a paused DW100c at $234.20, and an always-on DW100c at $876, with break-evens at 175.2 and 46.8 TB processed per month](/static/images/30-day/day-15-cost.png)

## The exercise: run the pipeline, load the pool, price both

`adf_local.py` simulates today's stack on the same lake — 13 bronze rows (the 9 silver trips plus 2 duplicates, a negative fare, and a missing zone), 9 silver trips, $137.50 gold — with nothing beyond the Python standard library. It runs the pipeline as five metered activities (Lookup, Copy, data flow, stored-procedure load, reconcile), lays the gold table across a dedicated pool's 60 distributions three ways, answers the revenue questions, and prices the daily pipeline, the pausable pool, and the serverless break-even at the list rates above.

```
$ python3 adf_local.py
ADF pipeline run: Lookup -> Copy -> DataFlow -> LoadGold
  LookupWatermark: bronze partition present, 13 raw rows
  CopyBronzeToStaging: 13 rows copied (4 DIU, 10 min)
  DataFlowCleanse: 13 staged -> 9 silver trips (8 vCores, 15 min), dropped 4 rows
  LoadGold (stored proc): 9 rows into dedicated pool, total $137.50 (expected $137.50)
  ReconcileGold: $137.50 == $137.50 OK
Activity runs this pipeline execution: 5

Dedicated pool layout (60 distributions):
  HASH(pu_zone): 3 of 60 distributions hold rows, counts [6, 2, 1] <- zone 132's 6 trips share one
  ROUND_ROBIN:   9 distributions hold 1 row each <- balanced, but every join shuffles
  dim_zone REPLICATE: 3 rows x 60 distributions = 180 copies, join is local everywhere

Revenue by date (gold) and by zone (the join HASH was chosen for):
  2026-11-01: 4 trips, $54.50
  2026-11-02: 3 trips, $57.50
  2026-11-03: 2 trips, $25.50
  Zone 132: 6 trips, $93.00
  Zone 170: 2 trips, $36.50
  Zone 236: 1 trips, $8.00

Cost model (list prices, USD):
  ADF daily pipeline, 30 runs/mo:
    orchestration: 5 runs x 30 = 150 activity runs x $1/1,000 = $0.15
    Copy:          4 DIU x 10 min x 30 runs = 20 DIU-hours x $0.25 = $5.00
    Data flow:     8 vCores x 15 min x 30 runs = 60 vCore-hours x $0.274 = $16.44
    pipeline total: $21.59/month
    same Copy on a self-hosted IR: 10 min x 30 x $0.10/hr = $0.50 (but the VM it runs on is yours to patch)
  Synapse dedicated DW100c always-on: $876.00/month + storage
  Synapse dedicated DW100c paused outside 8h x 22 days: 176 hrs x $1.20 + $23 storage = $234.20/month
  Synapse serverless: $5/TB processed; the 10 MB per-query minimum is a $0.00005 floor per query
  Break-even: serverless beats always-on DW100c below 175.2 TB processed/month (~5.8 TB/day);
  against the paused pool, below 46.8 TB/month. Above that, dedicated wins if queries repeat.
```

That output is real — this exact script was run to produce it. Read it the way a design review would:

- **The pipeline is five activity runs, and orchestration is a rounding error.** 150 activity runs a month cost $0.15. What costs money is the work inside the activities: the data flow's 8-vCore floor makes a 15-minute cleanse of 13 rows rent 2 vCore-hours, and across 30 runs that is $16.44 of the $21.59 total. On Azure, as on AWS, you do not pay for the graph — you pay for the compute the graph rents. Shrink the transform's runtime or move it into the warehouse as a stored procedure, and the pipeline bill collapses toward the Copy meter.
- **Sixty distributions, three of them occupied.** `HASH(pu_zone)` puts zone 132's 6 trips on one distribution, zone 170's 2 on another, zone 236's 1 on a third — 57 distributions idle, the same skew Day 10 showed on Redshift slices, because skew lives in the data, not the engine. At production scale the fix is also the same: hash on a higher-cardinality column (a trip ID, a customer key) when the join allows it, `ROUND_ROBIN` when nothing joins, and `REPLICATE` the 3-row dimension — 180 copies sounds wasteful until you price a shuffle.
- **The total survived its third cloud.** Bronze to staging to silver to gold, through a Copy, a data flow, and a stored procedure, and the pool still answers $137.50 — $54.50 / $57.50 / $25.50 by date, $93.00 / $36.50 / $8.00 by zone. The reconcile activity is not decoration; it is the Lookup-style control-total check that turns "the pipeline succeeded" into "the pipeline is correct," and it costs one activity run.
- **Pause is the pricing model.** Always-on DW100c is $876 a month before storage; the same pool awake only for business hours is $234.20; serverless processing 10 TB in a month is $50. The warehouse decision is not dedicated *or* serverless — most Synapse workspaces run both, serverless for exploration and dedicated for the dashboards that repeat, with ADF resuming and pausing the pool around the load. The failure mode is the pool nobody pauses, discovered on the invoice.

Stretch goal: add a tumbling-window trigger to the simulation — run the pipeline once per date partition (2026-11-01, 02, 03), each run loading only its partition with delete-then-insert into gold, then rerun 2026-11-02 and prove the total is still $137.50. Then price the hourly version of the pipeline and find which meter breaks first.

## Checks before you call it an Azure pipeline

- **Name the runtime per activity.** Every activity runs somewhere: Azure IR, managed VNet IR, or self-hosted IR. If you cannot say which and why, the defaults chose for you — and the managed VNet default can multiply pipeline-activity meters by two hundred.
- **Pin the DIUs and watch the debug cluster.** Copy throughput and data flow cluster size are cost dials with generous defaults. Set them deliberately, set the debug TTL short, and check the first invoice against the exercise's arithmetic.
- **Automate the pause.** A dedicated pool that is not paused outside its working hours is a standing rent for idle distributions. Resume-load-reconcile-pause belongs in the pipeline, not in a calendar reminder.
- **Choose distributions from the data.** HASH on the join key only after looking at its value distribution — zone 132 carrying two-thirds of the rows is visible in any `GROUP BY` before it becomes a hot distribution. REPLICATE small dimensions without guilt.
- **Reconcile inside the pipeline.** A control total checked by a Lookup activity, failing the run on mismatch, is cheaper than every downstream conversation about why the dashboard moved. $137.50 in, $137.50 out, every run.

Tomorrow, Day 16: Azure Databricks + Delta Lake — notebooks, jobs, and the Delta protocol, where the transform stops being drawn and goes back to being code.
