---
title: GCP BigQuery — Serverless Warehouse, Slots vs On-Demand, Partitioning and Clustering (Day 18 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-19
summary: Day 18 crosses to GCP for BigQuery, the warehouse that made serverless SQL normal. Storage and compute are fully separated, queries run on Dremel across slots you either rent by the byte scanned (on-demand, $6.25 per TiB) or by the slot-hour (editions), and partitioning plus clustering decide how many bytes a query touches in the first place. The exercise prices the same Nov 1 revenue query four ways on the 9-trip lake and shows the scan falling 70.4% before the 10 MB billing floor hides it.
slug: day-18-gcp-bigquery
tags: ["Data Engineering", "GCP BigQuery", "Google Cloud", "SQL", "Learning"]
---

# GCP BigQuery — Serverless Warehouse, Slots vs On-Demand, Partitioning and Clustering (Day 18 of 30)

*This is Day 18 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 17 looked at Microsoft Fabric, the unified pitch: one lake, every engine. Today the series crosses to Google Cloud, and to the service that arguably started the serverless-warehouse era: BigQuery. Athena (Day 9) showed pay-per-byte SQL over lake files; Redshift (Day 10) showed a warehouse you lay out by hand. BigQuery is both ideas fused — a real warehouse with managed storage, billed like a utility. The lesson in one sentence: in BigQuery you do not manage machines, you manage bytes scanned and slots consumed, and table layout is how you control both.*

![Columnar storage blocks on the left, some columns dimmed because the query never reads them, feeding a grid of compute slots on the right](/static/images/30-day/day-18-hero.png)

## The architecture: storage and compute that never meet

BigQuery's founding decision is total separation of storage and compute. Your tables live in Google's distributed file system (Colossus) in a columnar format (Capacitor), replicated and durable whether or not any query is running. Compute is a shared fleet running Dremel, Google's query engine from the 2010 paper that inspired half the industry: a query is broken into a tree of workers that scan column chunks in parallel, shuffle intermediate results over Google's internal network, and aggregate up the tree. There is no cluster to size, no node count to pick, no vacuum to schedule. You submit SQL; BigQuery decides how much parallelism the query gets.

That parallelism is measured in **slots**. A slot is a unit of compute — roughly a virtual CPU with its share of memory — and a big query may use hundreds or thousands of them for a few seconds. Slots are the currency of the whole system: on-demand pricing lends you slots and bills the bytes they read, while capacity pricing rents you slots directly. Everything in this article is a consequence of those two meters.

Three consequences follow from the architecture:

1. **Idle costs storage only.** No queries, no compute bill. The warehouse cannot be "left running" the way a provisioned Redshift cluster can; there is nothing to pause.
2. **Concurrency is elastic but shared.** On-demand projects draw from a pool of up to about 2,000 concurrent slots, shared across every query in the project. One analyst's giant scan and fifty dashboard refreshes compete for the same pool unless you buy reservations and assign them.
3. **Layout replaces tuning.** With no distribution styles or sort keys to set, the physical-design levers are partitioning and clustering (below), plus the oldest lever of all: only selecting the columns you need. Because storage is columnar, a query is billed for the logical size of the columns it references — `SELECT *` on a wide table is a billing decision, not a style choice.

BigQuery also queries data it does not own — external tables over files in Cloud Storage, increasingly through BigLake — which is the Athena-shaped pattern inside GCP. The managed-storage path is the default and the one priced here.

## Two meters: bytes scanned, or slot-hours

BigQuery compute has two pricing models, and picking between them is the main cost decision. US list prices, checked against Google's pricing page coverage in November–December 2026:

**On-demand** is the default. You pay **$6.25 per TiB of data processed**, with the first 1 TiB per month free, charges rounded up to the nearest MB and a **10 MB minimum** billed per table referenced and per query. That minimum matters more than it looks: a thousand tiny lookups against a small table bill 10 MB each, so chatty point queries are exactly what on-demand punishes. The virtue is zero commitment and zero idle cost — a project that runs three queries a month pays for three queries.

**Capacity pricing (editions)** rents slots by time instead of bytes. You create a reservation of slots in one of three editions, assign projects or folders to it, and queries stop caring how many bytes they scan:

| | On-demand | Standard | Enterprise | Enterprise Plus |
|---|---|---|---|---|
| Meter | Bytes processed | Slot-hours | Slot-hours | Slot-hours |
| US list price | $6.25 / TiB, first 1 TiB free | $0.04 / slot-hour | $0.06 / slot-hour | $0.10 / slot-hour |
| Capacity shape | Shared pool, up to ~2,000 slots/project | Autoscaling only, capped reservation size | Baseline + autoscaling, idle sharing | Baseline + autoscaling, strictest compliance features |
| Commitments | None | None | 1- and 3-year discounts | 1- and 3-year discounts |
| Billing grain | Per query, 10 MB floor | Per second, 1-minute minimum | Per second, 1-minute minimum | Per second, 1-minute minimum |
| Pick it when | Light, spiky, or unpredictable scans | Steady query volume, basic needs | Predictable heavy workloads, governance | Regulated data, advanced security controls |

Autoscaling editions add slots in blocks of 50 as queries demand them, up to a maximum you set, and bill only while they are allocated — so editions are not the old always-on flat-rate commitment, but baseline slots in Enterprise tiers do bill around the clock whether queries use them or not. That is the trap to price honestly: the exercise shows 100 slots held for a 730-hour month costing $2,920 on Standard, which only beats on-demand once you scan more than 467.2 TiB a month. Below that, on-demand is cheaper and simpler; most teams should start there and let the bill, not optimism, argue for reservations.

**Storage** bills separately under either model: about **$0.023 per GiB-month** for active logical storage (first 10 GiB free), dropping to about **$0.016 per GiB-month** for data unmodified for 90 consecutive days. The long-term discount is assessed per partition on partitioned tables — old daily partitions age into the cheaper rate while today's stays active — which is a quiet second reason to partition append-only data by date. At 1 TiB, that is $23.55/month active versus $16.38/month long-term, from the exercise run. Storage is rarely the problem in a BigQuery bill; unpruned scans are.

## Partitioning and clustering: deciding what a query touches

On-demand bills bytes processed, so the highest-leverage skill in BigQuery is making queries process fewer bytes. Two layout tools do that, and they compose.

**Partitioning** splits a table into segments by one column — a date/timestamp column (hourly to yearly), ingestion time, or an integer range — up to 10,000 partitions per table. A query filtering on the partition column skips whole partitions before scanning anything; pruned partitions contribute zero bytes. This is Day 9's Athena folder pruning and Day 10's zone maps, rebuilt as a table property: the filter column must be the layout column, or nothing is skipped. You can also set `require_partition_filter` so a query without a partition filter fails instead of quietly scanning the table — a guardrail worth turning on for large tables.

**Clustering** sorts data within each partition (or within an unpartitioned table) by up to four columns, in the order listed. BigQuery then skips storage blocks whose clustered values cannot match a filter, the same block-skipping idea as Redshift's zone maps. Two honest caveats: the exact saving is known only after the query runs — a dry run reports the pre-clustering upper bound, so clustered savings are real but not precisely predictable in advance — and Google's guidance is to prefer clustering over partitioning when partitions would hold less than about 10 GB each, since thousands of tiny partitions bloat metadata. Reclustering as new data lands is automatic and does not consume your query capacity.

The 9-trip lake, as a BigQuery table, is one DDL statement:

```sql
CREATE TABLE analytics.taxi_trips (
  pickup_date DATE,
  pu_zone     INT64,
  fare_usd    FLOAT64
)
PARTITION BY pickup_date
CLUSTER BY pu_zone
OPTIONS (require_partition_filter = TRUE);

-- The query this article prices four ways:
SELECT sum(fare_usd) AS revenue
FROM analytics.taxi_trips
WHERE pickup_date = DATE '2026-11-01';
```

Note what the query references: `pickup_date` in the filter and `fare_usd` in the aggregate. `pu_zone` is never read, so its bytes are never billed — column pruning is free and automatic, but only if you resist `SELECT *`.

## Honest comparison: Athena, Redshift, BigQuery

Days 9, 10, and 18 are three answers to the same question — where should SQL run over analytical data — and the differences are mostly about what you own:

| | Athena (Day 9) | Redshift (Day 10) | BigQuery (today) |
|---|---|---|---|
| Data lives in | Your S3 lake files | Managed warehouse storage | Managed warehouse storage (or external GCS) |
| Compute meter | $5.00 per TB scanned | RPU-hours, $1.50/hr floor at 4 RPU | $6.25 per TiB scanned, or slot-hours |
| Layout levers | Partition folders, file format, CTAS gold tables | Distribution style, sort key, vacuum | Partitioning, clustering, column selection |
| Idle cost | $0 | $0 Serverless compute; provisioned bills while running | $0 compute; storage rent only |
| Concurrency story | Per-query, workgroup limits | WLM queues, concurrency scaling | Shared slot pool or reservations per team |
| Wins when | Occasional questions over lake data you already store | Repeated dashboards on loaded tables, AWS-native stack | Heavy ad-hoc SQL at scale with no cluster to run |

The unit check from the exercise keeps the Athena comparison honest: BigQuery's $6.25 per TiB is $5.68 per TB (1 TiB = 1.0995 TB), so on-demand scanning is roughly 14% pricier per byte than Athena's $5.00 — before counting that BigQuery's managed columnar storage, caching, and slot parallelism usually make the same query faster, and that Athena's scan depends entirely on how well you laid out the lake files. Neither number decides anything alone; the workload shape does. Occasional exploration over an S3 lake belongs on Athena. A team running hundreds of dashboard queries a day over the same tables is in Redshift-or-BigQuery territory, and the choice there is usually ecosystem — AWS shop or GCP shop — more than engine. What BigQuery genuinely removes is the capacity conversation: no node types, no RPU base to tune, no pause schedule. What it adds is a new failure mode Redshift does not have: one unpartitioned `SELECT *` over a huge table, refreshed by a dashboard every minute, billing by the byte every time. Guardrails — `maximum_bytes_billed` per query, daily quotas per user and project, `require_partition_filter` — are part of the design, not an afterthought.

## Day 18 exercise: price the scan four ways (30 minutes)

Save `bigquery_local.py` — it models BigQuery's bytes-scanned math on the 9-trip lake using BigQuery's logical byte sizes (DATE, INT64, and FLOAT64 are 8 bytes each), applies the 10 MB billing floor, tests clustering block-skipping, then scales the same table shape up and prices it on-demand versus editions. Pure standard library, no installs. It loads the 9 trips, computes logical bytes for the Nov 1 query under each pruning combination, simulates clustered block-skipping, and prices both meters:

Run it:

```
Table taxi_trips: 9 trips, $137.50 total
  partition 2026-11-01: 4 rows, $54.50
  partition 2026-11-02: 3 rows, $57.50
  partition 2026-11-03: 2 rows, $25.50

Bytes scanned for Nov 1 revenue (logical bytes, toy scale):
  SELECT * , no partition filter   :  216 bytes scanned, billed 10,000,000 bytes (10 MB floor)
  needed columns, no partition    :  144 bytes scanned, billed 10,000,000 bytes (10 MB floor)
  SELECT * , partitioned by date  :   96 bytes scanned, billed 10,000,000 bytes (10 MB floor)
  needed columns + partition prune:   64 bytes scanned, billed 10,000,000 bytes (10 MB floor)
  Column + partition pruning cuts the scan by 70.4% (216 -> 64 bytes) before the floor applies.

Clustering: query pu_zone = 170, blocks of 3 rows (3 blocks):
  CLUSTER BY pu_zone: reads 1 of 3 blocks
  unclustered:        reads 3 of 3 blocks
  (In BigQuery the clustered saving is known only after the query runs;
   a dry run reports the pre-clustering upper bound.)

Scaled scenario: 365 daily partitions, 4 GiB/day all columns, 1 GiB/day for pickup_date + fare_usd
Same Nov-1-style query (one day's revenue), priced on-demand:
  SELECT * , no partition filter   :    1460 GiB scanned = $8.9111/query, $267.33/month as a daily dashboard
  needed columns, no partition    :     365 GiB scanned = $2.2278/query, $66.83/month as a daily dashboard
  needed columns + partition prune:       1 GiB scanned = $0.0061/query, $0.18/month as a daily dashboard

One query scanning 100 GiB, run on 500 slots for 60s (8.33 slot-hours):
  On-demand:            $0.6104  (100 GiB at $6.25/TiB)
  Standard        edition: $0.3333  (8.33 slot-hours at $0.04/slot-hour)
  Enterprise      edition: $0.5000  (8.33 slot-hours at $0.06/slot-hour)
  Enterprise Plus edition: $0.8333  (8.33 slot-hours at $0.10/slot-hour)

Break-even: 100 slots held 730 hours/month vs on-demand scanning:
  Standard       : $2,920.00/month = 467.2 TiB of on-demand scans
  Enterprise     : $4,380.00/month = 700.8 TiB of on-demand scans
  Enterprise Plus: $7,300.00/month = 1168.0 TiB of on-demand scans

Storage: 1 TiB logical, active $0.023/GiB-month, long-term $0.016/GiB-month
  active: $23.55/month   long-term (90 days unmodified): $16.38/month

Unit check: BigQuery $6.25/TiB vs Athena $5.00/TB (Day 9). 1 TiB = 1.0995 TB,
  so BigQuery on-demand is $5.68 per TB scanned.
```

![Bytes scanned for the Nov 1 revenue query falling from 216 bytes with SELECT star and no partition filter to 64 bytes with needed columns and partition pruning, and the same shape at scale falling from 1,460 GiB and $267.33 a month to 1 GiB and $0.18 a month](/static/images/30-day/day-18-pruning.png)

![The same 100 GiB query priced four ways: on-demand $0.61, Standard edition $0.33, Enterprise $0.50, Enterprise Plus $0.83, with 100-slot monthly break-evens of 467.2, 700.8, and 1,168.0 TiB of on-demand scans](/static/images/30-day/day-18-slots-vs-ondemand.png)

## Read the output

- **The total survived the move to GCP.** Three partitions, $54.50 + $57.50 + $25.50 = $137.50 — the same lake total Athena queried on Day 9 and Redshift loaded on Day 10. Four engines so far, one number. If a migration total ever disagrees, stop and fix the load before trusting a single dashboard.
- **Pruning multiplies, it does not add.** Column pruning alone takes the Nov 1 scan from 216 to 144 bytes; partition pruning alone takes it to 96; both together reach 64 bytes, a 70.4% cut. At scale the same shape is brutal: the daily dashboard falls from $267.33/month (`SELECT *`, no partition filter) to $0.18/month (needed columns, one partition). Almost every shocking BigQuery bill is the first line of that table with a refresh timer attached.
- **The 10 MB floor hides everything at toy scale.** All four toy queries bill exactly 10,000,000 bytes, because the minimum dominates. That is the honest reason small-table experiments never reveal scan costs — and why the free 1 TiB/month makes BigQuery effectively free for learning while teaching you nothing about production bills unless you model the scaled shape, as the script does.
- **Clustering skips blocks, with an asterisk.** Filtering `pu_zone = 170` reads 1 of 3 blocks clustered versus all 3 unclustered, because clustering sorts zone 170's rows together. But unlike partition pruning, the saving is confirmed only after execution; budget with the dry-run upper bound and treat clustering gains as found money.
- **Slots win on utilization, not on principle.** The 100 GiB query costs $0.61 on-demand, $0.33 on Standard slots, $0.50 on Enterprise, and $0.83 on Enterprise Plus — the same work, four prices, because editions bill time and on-demand bills bytes. A query that scans a lot but finishes fast favors slots; a query that scans little but runs long (complex joins, skewed shuffles) favors on-demand. And the break-even table is the reservation decision in one line: 100 Standard slots held around the clock must replace 467.2 TiB of monthly scans before they pay for themselves.

Three checks to do yourself: change the scaled scenario to 30 days of partitions and watch the unpruned dashboard cost fall while the pruned one stays at $0.18 — partitioning's value grows with table age. Set `slots = 100` and `seconds = 600` in the script (same slot-hours, slower query) and confirm the edition prices do not move while nothing about the scan changed. Then add a fourth column to `COL_BYTES` with a wide STRING size and rerun: `SELECT *` gets more expensive, the needed-columns line does not — that asymmetry is the whole column-pruning argument.

## Checks before you call a BigQuery table designed

- **Partition on the filter every query uses** — usually date — and turn on `require_partition_filter` for large tables, so a missing filter fails loudly instead of billing a full scan.
- **Cluster on the next filter columns** (up to four, most-used first), especially when partitions would be small; remember the saving is verified after the run, not promised by the dry run.
- **Ban `SELECT *` in production queries.** Column pruning is the only optimization that is free, automatic, and available on every table — and the easiest to throw away.
- **Set the guardrails before the first dashboard:** `maximum_bytes_billed` on scheduled queries, daily quotas per user and project, and alerts on bytes billed by user, so one bad query is an error message instead of an invoice.
- **Stay on-demand until the math flips.** Compute your monthly TiB scanned; only when it approaches the break-even for the slots you would actually keep busy — 467.2 TiB/month for 100 Standard slots held 730 hours — do editions earn their complexity.
- **Reconcile after every load,** row count and a control total against the source. The warehouse will answer wrong questions with total confidence if 8 of 9 trips landed.

Tomorrow, Day 19: GCP Dataflow + Apache Beam — batch and streaming in one programming model, and what a unified pipeline actually costs to run.
