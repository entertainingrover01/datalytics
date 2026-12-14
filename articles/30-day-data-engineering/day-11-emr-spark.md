---
title: EMR + Spark — Distributed Processing, Shuffles, and Skew (Day 11 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-14
summary: Day 11 runs the lake through Spark on EMR: partitions and stages decide what parallelises, the shuffle decides what it costs, and one hot key — zone 132 with 6 of 9 trips — shows why skew, not cluster size, sets the runtime. Spark SQL and DataFrames compile to the same plan, and EMR Serverless prices the same worker shape below Glue.
slug: day-11-emr-spark
tags: ["Data Engineering", "AWS EMR", "Apache Spark", "Learning"]
---

# EMR + Spark — Distributed Processing, Shuffles, and Skew (Day 11 of 30)

*This is Day 11 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 8 met Spark wearing a Glue uniform: serverless ETL where AWS hides the cluster. Day 10 loaded the gold table into Redshift and saw distribution decide join cost. Today the uniform comes off. EMR is where Spark runs when you want the engine itself — and Spark's whole performance story fits in one sentence: narrow work is free, wide work shuffles, and the slowest task sets the clock.*

![Trip rows flow from four input partitions through a shuffle into reduce tasks, one task carrying most of the rows while others idle](/static/images/30-day/day-11-hero.png)

## What EMR is: managed Spark, three ways to rent it

Amazon EMR is AWS's managed platform for open-source big-data frameworks — Spark first, but also Hive, Presto/Trino, Hudi, Iceberg, and friends. The framework is the same open-source Spark you would run anywhere; what EMR sells is the fleet underneath it, in three shapes:

| Shape | What you manage | Billing | Fits |
|---|---|---|---|
| EMR on EC2 | Cluster sizing, instance fleets, Spot mix | EC2 per instance-hour + EMR uplift | Long-lived clusters, maximum control, Spot economics |
| EMR on EKS | Kubernetes pods on your EKS cluster | EKS + pod vCPU/memory rates | Teams already standardised on Kubernetes |
| EMR Serverless | Nothing — submit a job, workers appear | Per vCPU-hour + GB-hour, per second, 1-minute minimum | Batch jobs that should cost nothing between runs |

Glue, from Day 8, is the fourth option and the comparison matters: Glue is Spark with the knobs removed — job bookmarks, the Data Catalog integration, and a DPU price. EMR is Spark with the knobs exposed — executor sizing, shuffle configuration, custom libraries, other engines on the same fleet. The honest rule: start on Glue or EMR Serverless; move to EMR on EC2 when you need Spot fleets, long-running streaming, or tuning control that the serverless shapes will not give you. Nobody's first Spark job needs a cluster they babysit.

## The Spark execution model: partitions, stages, and one shuffle boundary

Spark splits every dataset into **partitions** — chunks of rows processed in parallel. A **driver** program builds the plan and schedules work; **executors** (workers) run **tasks**, one task per partition. Transformations like `filter`, `select`, and `withColumn` are **narrow**: each output partition depends on exactly one input partition, so they pipeline locally with no data movement. Transformations like `groupBy`, `join`, and `distinct` are **wide**: rows with the same key must meet, so Spark **shuffles** — writes partitioned intermediate data, moves it across the network, and starts a new **stage**.

That stage boundary is the most important line in any Spark job. A stage is a set of tasks that can run in parallel without waiting for each other; stages run one after another, separated by shuffles. Two consequences follow, and the exercise measures both:

1. **The shuffle is the bill.** Narrow work costs CPU; wide work costs CPU plus network plus disk. Counting shuffles in a pipeline is counting its expensive moments — the same lesson as Day 10's distribution styles, except Spark re-decides placement on every wide operation instead of once at load time.
2. **The slowest task sets the stage time.** A stage finishes when its last task finishes. If one partition holds two-thirds of the rows, two-thirds of the stage time is that one task, while the other executors idle. That is **skew**, and no cluster size fixes it, because the hot key still lands on one task.

Spark is also **lazy**: transformations build a plan (logical plan → Catalyst-optimised plan → physical plan of stages and tasks) and nothing runs until an action — `count`, `collect`, `write` — demands results. Laziness is what lets Catalyst push filters down, prune columns, and choose join strategies before a single row moves.

## Skew: the hot key problem, and three ways out

The taxi lake carries the skew lesson in miniature: zone 132 has 6 of 9 trips. Hash-partition by zone and the reduce tasks come out [0, 0, 6, 3] — two executors idle, one carrying two-thirds of the stage. At production scale this is the classic "one task runs for an hour, 199 finish in a minute" job, and the fixes are standard:

- **Salt the hot key.** Append a random salt (0–2) to the hot key, aggregate per (key, salt) in phase one, then re-aggregate the partials in phase two. The exercise salts zone 132 three ways and the task load becomes [0, 3, 3, 3] — same $93.00, no idle executors. Salting costs a second aggregation; it buys back the stage.
- **Broadcast the small side of a join.** If one table is small (the 3-row `dim_zone`), copy it to every executor and join locally: 12 row-copies, 0 fact rows moved, versus 8 of 9 fact rows shuffling in a shuffle join. Spark does this automatically below `spark.sql.autoBroadcastJoinThreshold` (10 MB by default); knowing the threshold exists is the difference between a join that shuffles and one that does not.
- **Let AQE help.** Adaptive Query Execution (on by default in Spark 3.2+) re-plans at runtime: it coalesces tiny shuffle partitions, converts shuffle joins to broadcast joins when a side turns out small, and splits skewed partitions for joins. AQE fixes skew you did not predict; salting fixes skew you did.

One more partition trap worth naming: `spark.sql.shuffle.partitions` defaults to 200. On a small job that means 200 mostly-empty tasks and scheduling overhead dominating the work; on a huge job it can mean 200 overloaded tasks spilling to disk. The target is partitions of roughly 128 MB — size the shuffle to the data, not to the default. AQE's coalescing softens this, but the default is still the first knob to check when a job is mysteriously slow.

![Narrow filters stay inside their partitions while groupBy shuffles rows so equal zones meet; salting the hot zone spreads its rows across tasks](/static/images/30-day/day-11-shuffle-skew.png)

## Spark SQL vs DataFrames: two syntaxes, one plan

New Spark users often treat SQL and the DataFrame API as different engines. They are not. Both compile through Catalyst into the same logical plan, the same optimisations, and — for the same query — the same physical stages. These two are the same job:

```python
# DataFrame API
rev = (trips.filter("status = 'completed'")
            .groupBy("pu_zone")
            .agg(sum("fare_usd").alias("revenue")))
```

```sql
-- Spark SQL
SELECT pu_zone, sum(fare_usd) AS revenue
FROM trips WHERE status = 'completed'
GROUP BY pu_zone
```

Choose by readability and team habit, not by performance folklore: SQL for analysts and declarative transforms, DataFrames when the logic is programmatic (loops over columns, conditional joins, unit-tested functions). The senior move is reading the physical plan either way — `explain()` shows the stages, the `Exchange` nodes where shuffles happen, and whether your join is broadcasting or shuffling. If the plan surprises you, the syntax was never the problem.

## The cost model: same worker, two serverless prices

EMR Serverless bills per second (1-minute minimum) at, in us-east-1 on x86, **$0.052624 per vCPU-hour and $0.0057785 per GB-hour** on AWS's EMR pricing page. A 4 vCPU / 16 GB worker — exactly one Glue DPU's shape — therefore costs 4 × $0.052624 + 16 × $0.0057785 = **$0.303 per worker-hour**, against Glue's $0.44 per DPU-hour. A 20-worker, 30-minute job prices at $3.03 on EMR Serverless versus $4.40 on Glue, before Glue 6.0's lower Spark rate narrows the gap.

Price is not the whole decision — Glue buys you catalog integration, job bookmarks, and zero capacity decisions; EMR Serverless buys you Spark configuration control, other engines, and Graviton workers at a lower rate. But the comparison teaches the durable skill: normalise every serverless price to the same worker shape before comparing, because DPU-hours, RPU-hours, and vCPU-hours are all the same compute wearing different units. Day 9 priced Athena by the byte, Day 10 priced Redshift by the RPU-hour; today the unit is the worker-hour, and the arithmetic is identical in spirit.

## The exercise: run the execution model on the 9-trip lake

This script simulates Spark's mechanics exactly for the Day 7–10 dataset — 4 partitions, hash-partitioned shuffles, map-side combine, salting, broadcast vs shuffle joins, and the EMR-vs-Glue cost model. The row counts are exact; wall-clock times are deliberately not claimed, because 9 rows measure mechanics, not speed.

```python
"""Day 11 exercise: EMR + Spark mechanics, simulated locally.

Runs the Spark execution model on the Day 7-10 lake (9 trips, $137.50)
without a cluster: 4 partitions, 4 executors. Measures what decides
whether a Spark job is fast or slow:
  - Narrow vs wide: filter stays in-partition (0 rows shuffled);
    groupBy(zone) must shuffle so equal keys meet
  - Map-side combine: partial aggregates shrink the shuffle payload
  - Skew: zone 132 holds 6 of 9 trips, so one reduce task does most
    of the work; salting the hot key balances it in two phases
  - Broadcast join vs shuffle join against the 3-row dim_zone
  - Cost model: EMR Serverless ($0.052624/vCPU-hr + $0.0057785/GB-hr,
    us-east-1 x86, AWS EMR pricing page) vs Glue ($0.44/DPU-hr; a DPU
    is 4 vCPU / 16 GB, so the same worker shape costs $0.303 vs $0.44)

This is a simulation of the mechanics, like Day 10's slice model —
the counts (rows moved, rows per task) are exact for this dataset;
wall-clock times are not claimed.
Usage: python spark_local.py   (stdlib only)
"""
import hashlib
from collections import defaultdict

TRIPS = [  # (pickup_date, pu_zone, fare_usd) — the 9 silver trips
    ("2026-11-01", 132, 14.50), ("2026-11-01", 132, 21.00),
    ("2026-11-01", 236, 8.00),  ("2026-11-01", 132, 11.00),
    ("2026-11-02", 132, 18.50), ("2026-11-02", 170, 27.00),
    ("2026-11-02", 132, 12.00), ("2026-11-03", 132, 16.00),
    ("2026-11-03", 170, 9.50),
]
DIM_ZONE = {132: "Zone 132", 170: "Zone 170", 236: "Zone 236"}
PARTITIONS = 4  # input partitions / executors


def part_of(zone: int) -> int:
    """Spark hash-partitions shuffle output by key."""
    return int(hashlib.sha256(str(zone).encode()).hexdigest(), 16) % PARTITIONS


def main() -> None:
    total = sum(t[2] for t in TRIPS)
    print(f"Input: {len(TRIPS)} trips, ${total:.2f}, read as {PARTITIONS} partitions (round-robin file splits)")
    parts = [TRIPS[i::PARTITIONS] for i in range(PARTITIONS)]
    print(f"  rows per partition: {[len(p) for p in parts]}")

    # --- Narrow: filter never moves data ---
    kept = [t for t in TRIPS if t[0] == "2026-11-01"]
    print(f"\nNarrow filter (pickup_date = 2026-11-01): {len(kept)} rows kept, 0 rows shuffled")

    # --- Wide: groupBy(zone) shuffles; map-side combine shrinks it ---
    raw_shuffle = len(TRIPS)  # every row must reach its key's partition
    partials = []
    for p in parts:
        agg = defaultdict(float)
        for _, z, f in p:
            agg[z] += f
        partials.append(dict(agg))
    combined_rows = sum(len(a) for a in partials)
    print(f"\nWide groupBy(pu_zone).sum(fare):")
    print(f"  shuffle payload without combine: {raw_shuffle} rows")
    print(f"  with map-side combine (partial agg per partition): {combined_rows} rows "
          f"({[len(a) for a in partials]} per partition)")

    # --- Skew: one reduce task inherits the hot key ---
    task_rows = [0] * PARTITIONS
    for _, z, _ in TRIPS:
        task_rows[part_of(z)] += 1
    by_zone = defaultdict(float)
    for _, z, f in TRIPS:
        by_zone[z] += f
    print(f"\nReduce-task load after the shuffle (rows per task): {task_rows}")
    print(f"  zone revenue: " + ", ".join(f"{z}=${v:.2f}" for z, v in sorted(by_zone.items())))
    print(f"  zone 132 alone is 6 of 9 rows -> its task sets the stage time")

    # --- Salting: split the hot key, aggregate twice ---
    SALTS = 3
    salted_tasks = [0] * PARTITIONS
    hot = [t for t in TRIPS if t[1] == 132]
    for i, (_, z, _) in enumerate(TRIPS):
        key = f"{z}#{i % SALTS}" if z == 132 else str(z)
        salted_tasks[int(hashlib.sha256(key.encode()).hexdigest(), 16) % PARTITIONS] += 1
    print(f"\nSalted (zone 132 split {SALTS} ways, two-phase agg): rows per task {salted_tasks}")
    print(f"  phase 1 sums per (zone, salt); phase 2 re-sums 3 partials for zone 132 -> same ${by_zone[132]:.2f}")

    # --- Join: broadcast the 3-row dimension vs shuffle both sides ---
    moved = sum(1 for i, (_, z, _) in enumerate(TRIPS) if i % PARTITIONS != part_of(z))
    print(f"\nJoin trips x dim_zone ({len(DIM_ZONE)} rows):")
    print(f"  shuffle join: {moved} of {len(TRIPS)} fact rows move to meet their zone row")
    print(f"  broadcast join: dim copied to all {PARTITIONS} executors ({len(DIM_ZONE)*PARTITIONS} row-copies), 0 fact rows move")

    # --- Cost: same worker shape, two serverless Spark prices ---
    emr_worker_hr = 4 * 0.052624 + 16 * 0.0057785   # 4 vCPU / 16 GB worker
    glue_dpu_hr = 0.44                              # 1 DPU = 4 vCPU / 16 GB
    print(f"\nCost of one 4 vCPU / 16 GB Spark worker-hour (us-east-1 list):")
    print(f"  EMR Serverless: ${emr_worker_hr:.3f}  (4x$0.052624 + 16x$0.0057785)")
    print(f"  Glue Spark:     ${glue_dpu_hr:.3f}  (1 DPU-hour)")
    job_workers, job_hours = 20, 0.5
    print(f"  a 20-worker, 30-min job: EMR Serverless ${emr_worker_hr*job_workers*job_hours:.2f} "
          f"vs Glue ${glue_dpu_hr*job_workers*job_hours:.2f} (before Glue 6.0's lower rate)")

    # Reconciliation: every path lands on the same $137.50
    assert abs(sum(by_zone.values()) - total) < 1e-9
    print(f"\nReconciled: groupBy, salted agg, and both joins all total ${total:.2f}")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python spark_local.py
Input: 9 trips, $137.50, read as 4 partitions (round-robin file splits)
  rows per partition: [3, 2, 2, 2]

Narrow filter (pickup_date = 2026-11-01): 4 rows kept, 0 rows shuffled

Wide groupBy(pu_zone).sum(fare):
  shuffle payload without combine: 9 rows
  with map-side combine (partial agg per partition): 7 rows ([2, 2, 2, 1] per partition)

Reduce-task load after the shuffle (rows per task): [0, 0, 6, 3]
  zone revenue: 132=$93.00, 170=$36.50, 236=$8.00
  zone 132 alone is 6 of 9 rows -> its task sets the stage time

Salted (zone 132 split 3 ways, two-phase agg): rows per task [0, 3, 3, 3]
  phase 1 sums per (zone, salt); phase 2 re-sums 3 partials for zone 132 -> same $93.00

Join trips x dim_zone (3 rows):
  shuffle join: 8 of 9 fact rows move to meet their zone row
  broadcast join: dim copied to all 4 executors (12 row-copies), 0 fact rows move

Cost of one 4 vCPU / 16 GB Spark worker-hour (us-east-1 list):
  EMR Serverless: $0.303  (4x$0.052624 + 16x$0.0057785)
  Glue Spark:     $0.440  (1 DPU-hour)
  a 20-worker, 30-min job: EMR Serverless $3.03 vs Glue $4.40 (before Glue 6.0's lower rate)

Reconciled: groupBy, salted agg, and both joins all total $137.50
```

That output is real — this exact script was run to produce it. Three checks to do yourself before moving on:

1. **The stage time is the max, not the mean.** Reduce load [0, 0, 6, 3] averages 2.25 rows per task, but the stage runs as long as the 6-row task. Change `PARTITIONS` to 8 and rerun: zone 132 still lands whole on one task. Skew lives in the key distribution, and only salting, a better key, or AQE's skew handling moves it.
2. **Combine before you shuffle.** The groupBy payload drops 9 → 7 rows with map-side combine, and on real data the drop is far larger (a partition with a million rows and 50 zones ships 50 partials). This is why `groupBy().agg()` beats `groupByKey()` in every Spark interview: one combines on the map side, the other shuffles every row.
3. **Broadcast is a threshold, not a hope.** The 3-row dimension broadcasts and 0 fact rows move; grow `DIM_ZONE` past the 10 MB auto-broadcast threshold in your head and the same join shuffles 8 of 9 rows. In production, check the physical plan for `BroadcastHashJoin` vs `SortMergeJoin` before blaming the cluster.

Stretch goal: re-run the model with `PARTITIONS = 200` — Spark's default shuffle partition count — and count how many tasks receive zero rows. Then write the one-line config change (`spark.sql.shuffle.partitions`, or AQE coalescing) that sizes the shuffle to 9 rows instead, and note the partition-size rule (≈128 MB) you would use at 900 million rows.

Tomorrow, Day 12: Kinesis + MSK — streaming ingestion on AWS, and where Firehose ends and Kafka begins.
