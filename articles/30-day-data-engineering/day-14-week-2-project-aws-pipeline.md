---
title: Week 2 Project — One End-to-End AWS Pipeline, S3 to Glue to Athena and Redshift (Day 14 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-15
summary: Day 14 is the Week 2 project. Six days of AWS parts — Glue (Day 8), Athena (Day 9), Redshift (Day 10), EMR (Day 11), Kinesis (Day 12), Step Functions (Day 13) — become one pipeline: land in S3 bronze, clean with Glue into silver, aggregate gold with Athena, load Redshift, orchestrate the whole thing, and reconcile the $137.50 at every stage. Priced honestly, the daily pipeline costs $77.25 a month lake-only, and the warehouse is a separate serving decision.
slug: day-14-week-2-project-aws-pipeline
tags: ["Data Engineering", "AWS", "Amazon S3", "AWS Glue", "Amazon Athena", "Amazon Redshift", "AWS Step Functions", "Learning"]
---

# Week 2 Project — One End-to-End AWS Pipeline, S3 to Glue to Athena and Redshift (Day 14 of 30)

*This is Day 14 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Week 2 was the AWS deep dive: Glue jobs and the Data Catalog on Day 8, Athena SQL on the lake on Day 9, Redshift distribution and sort keys on Day 10, EMR and Spark on Day 11, Kinesis streaming on Day 12, and Step Functions orchestration on Day 13. Each day proved one part on the same 9-trip, $137.50 taxi lake. Today is the project day, and project days have a different rule: no new services. The job is to wire the parts into one pipeline that runs itself, survives a rerun, and proves its own total at every stage.*

![Bronze, silver, and gold lake layers feed a pipeline that branches to two serving engines, rejoins, and ends at a reconciliation check, with an orchestration loop over the top](/static/images/30-day/day-14-hero.png)

## The architecture: five stages, one contract per stage

The pipeline is deliberately boring, because boring is what production looks like when it is working:

| Stage | Service | Input contract | Output contract |
|---|---|---|---|
| 1. Land | S3 bronze | Files as the source sent them | 13 raw rows, unedited, replayable |
| 2. Clean | Glue job (Day 8) | Bronze partition for the logical date | 9 silver trips, deduped, validity-checked, partitioned by `pickup_date` |
| 3. Aggregate | Athena CTAS (Day 9) | Silver, catalogued in the Glue Data Catalog | Gold daily revenue: 3 rows in S3 |
| 4. Load | Redshift `COPY` (Day 10) | Gold files in S3 | Gold table in the warehouse, partitions overwritten |
| 5. Reconcile | Step Functions gate (Day 13) | Silver, gold, and warehouse totals | Execution succeeds only if all three equal $137.50 |

Three design decisions carry the whole thing, and each one came from an earlier day.

**Bronze is evidence, not a product (Day 7).** Stage 1 filters nothing. The two duplicate sends and the two negative fares land in bronze exactly as arrived. That feels wasteful until the first time silver is wrong: then bronze is the replay button, and a cleaned bronze would have destroyed the evidence needed to rebuild correctly. Storage is the cheapest line in the cost model below, so keeping raw history is close to free insurance.

**Every stage overwrites its partition; nothing appends (Days 6 and 13).** The Glue job rewrites the silver partition for the logical date. The Athena CTAS rewrites gold. The Redshift load deletes the gold partitions being loaded, then inserts. That single habit is what makes retries safe, backfills routine, and "just run it again" a sentence an on-call engineer can say without fear. The exercise runs the pipeline twice to prove it.

**Reconciliation is a gate, not a report (Day 7, enforced by Day 13).** The last state in the machine compares three totals computed by three different engines — silver in the lake, gold from Athena, the warehouse table in Redshift — against each other and against the expected control total. A mismatch fails the execution and notifies. It does not publish the dashboard and log a warning nobody reads. A pipeline that cannot prove its total is a pipeline that will eventually publish a wrong one quietly.

Where do EMR (Day 11) and Kinesis (Day 12) fit? Honestly: not in this pipeline, and saying so is part of the project. EMR earns its place when a transform outgrows Glue's managed Spark or needs custom libraries and cluster control; this daily clean-and-aggregate does not. Kinesis earns its place when the source is a stream and freshness is measured in seconds; this source lands daily files. Knowing which services to leave out is the same skill as knowing which to put in — the architecture diagram should be as small as the problem allows.

![The Week 2 pipeline under a Step Functions orchestration bar: S3 bronze with 13 raw rows feeds a Glue dedupe-and-validity job, silver holds 9 trips and $137.50 partitioned by date, Athena CTAS builds gold in S3, Redshift COPY loads the warehouse table, and a reconcile gate checks silver equals gold equals warehouse](/static/images/30-day/day-14-architecture.png)

## Orchestration: the state machine is the runbook

Day 13's state machine wraps the five stages without changing them: EventBridge Scheduler starts an execution daily with the logical date as input, each stage is a Task with a Retry policy for transient failures, validation failures take the Catch path to quarantine, and the reconcile gate is the final Choice before Notify. Thirteen transitions per successful run, retries included in the count when they happen.

The operational properties are the point, not the JSON. A Glue job throttled at 2 a.m. retries with backoff and the run recovers without a human. An empty bronze partition fails validation, quarantines, and loads nothing — instead of publishing an empty gold table that looks like a quiet day. A backfill for last Tuesday is an execution with last Tuesday as its input, overwriting last Tuesday's partitions and no others. And months later, the execution history answers what ran, with what input, how many attempts, and where it stopped. That history is the difference between a script someone runs and a system a team trusts.

## The honest cost: $77.25 a month, and the warehouse is optional

Project day is also pricing day, because an architecture you cannot price is a guess. The exercise models a realistic small production shape — a 1 TB lake, a daily Glue job, analysts scanning gold with Athena — at us-east-1 list prices verified in December 2026:

- **S3 Standard storage: $0.023 per GB-month** for the first 50 TB. A 1 TB lake across bronze, silver, and gold is 1,024 × $0.023 = **$23.55/month**. This is the only line that bills while idle, and it is the cheapest insurance in the stack.
- **Glue: $0.308 per DPU-hour** on Glue 6.0 (older runtimes are $0.44 — pinning the job version is a pricing decision, not just a runtime one). A 10-DPU job running 30 minutes a day is 150 DPU-hours a month: **$46.20/month**, and the largest line. Right-sizing workers and runtime is where Glue cost is won or lost.
- **Athena: $5.00 per TB scanned.** Analysts scanning 50 GB of gold a day is 1.5 TB a month: **$7.50/month**. Partition pruning and the gold table itself are what keep this number small — Day 9's lesson, now visible as a budget line.
- **Step Functions Standard: $0.025 per 1,000 transitions**, 4,000 free monthly. Thirteen transitions a day is 390 a month: **$0.00**.
- **Lake-only total: $77.25/month**, with every compute line at $0 while idle.

Then the serving decision, priced separately because it is one: **Redshift Serverless** at $0.375 per RPU-hour (Day 10's $1.50/hour floor at the 4-RPU base) plus managed storage at $0.024 per GB-month. A 4-RPU warehouse active two hours a day with 100 GB stored adds **$92.40/month**, taking the total to **$169.65**. That premium buys Day 10's bargain — loaded, distributed, sorted tables answering repeated dashboard queries at predictable latency. If the gold table gets scanned a few times a day by analysts, Athena alone is the honest answer and the warehouse is $92.40 of idle capacity looking for a workload. If fifty dashboards refresh against it all day, the warehouse earns its keep and Athena's per-scan tax becomes the expensive option. The pipeline does not care which you pick; the reconcile gate checks both totals either way.

![Monthly cost bars for the daily pipeline: S3 1 TB lake $23.55, Glue 6.0 $46.20, Athena $7.50, Step Functions $0.00 inside the free tier, lake-only total $77.25 a month, with Redshift Serverless adding $92.40 as a separate serving decision](/static/images/30-day/day-14-cost.png)

## The exercise: run the whole pipeline locally

`pipeline_local.py` runs all five stages on the same lake the series has carried since Day 7 — 13 bronze rows including the two duplicates and two negative fares, 9 silver trips, $137.50 — using only the Python standard library. Stage 4 uses sqlite3 as the stand-in warehouse; the load pattern (delete the partitions, then insert) is the real one. It runs the pipeline twice, reconciles on both runs, and prints the cost model above.

```python
"""Day 14 exercise: the Week 2 AWS pipeline, run locally.
Simulates S3 -> Glue -> Athena/Redshift, orchestrated end to end, on the
same taxi lake as Days 7-13 (13 bronze rows, 9 silver trips, $137.50):
  Stage 1 Land (S3 bronze):     13 raw rows, duplicates and bad fares kept
  Stage 2 Clean (Glue job):     dedupe + validity filter -> 9 silver trips
  Stage 3 Gold (Athena CTAS):   revenue by pickup_date
  Stage 4 Load (Redshift COPY): gold lands in a warehouse table (sqlite3)
  Stage 5 Reconcile:            silver == gold == warehouse == $137.50
  Then: an idempotent rerun, and an honest monthly cost model.
Usage: python3 pipeline_local.py   (standard library only)
"""
import sqlite3
from collections import defaultdict
from decimal import Decimal

# (vendor, pickup, dropoff, pu_zone, fare) -- fares in cents, no float money
BRONZE = [
    (1, "2026-11-01 08:02", "2026-11-01 08:20", 132, 1450),
    (2, "2026-11-01 09:15", "2026-11-01 09:40", 132, 2100),
    (1, "2026-11-01 10:05", "2026-11-01 10:12", 236, 800),
    (1, "2026-11-01 11:00", "2026-11-01 11:30", 132, 1100),  # late row, backfilled Day 7
    (2, "2026-11-02 08:30", "2026-11-02 08:55", 132, 1850),
    (1, "2026-11-02 12:00", "2026-11-02 12:30", 170, 2700),
    (2, "2026-11-02 18:45", "2026-11-02 19:10", 132, 1200),
    (1, "2026-11-03 09:00", "2026-11-03 09:25", 132, 1600),
    (2, "2026-11-03 14:10", "2026-11-03 14:40", 170, 950),
    (1, "2026-11-01 08:02", "2026-11-01 08:20", 132, 1450),  # duplicate send
    (1, "2026-11-03 09:00", "2026-11-03 09:25", 132, 1600),  # duplicate send
    (2, "2026-11-02 20:00", "2026-11-02 20:15", 170, -500),  # invalid fare
    (1, "2026-11-03 21:00", "2026-11-03 21:10", 236, -300),  # invalid fare
]
EXPECTED_CENTS = 13750


def money(cents: int) -> str:
    return f"${Decimal(cents) / 100:.2f}"


def run_pipeline(warehouse: sqlite3.Connection) -> dict:
    # Stage 1 -- Land: S3 bronze keeps exactly what arrived.
    bronze = list(BRONZE)
    print(f"Stage 1 Land (S3 bronze): {len(bronze)} raw rows landed, nothing filtered")

    # Stage 2 -- Clean: the Glue job. Dedupe on the business key
    # (vendor + pickup + dropoff + fare), then the Day 2 validity rule.
    seen, silver, dupes, invalid = set(), [], 0, 0
    for vendor, pickup, dropoff, zone, fare in bronze:
        key = (vendor, pickup, dropoff, fare)
        if key in seen:
            dupes += 1
            continue
        seen.add(key)
        if fare <= 0 or dropoff <= pickup:
            invalid += 1
            continue
        silver.append((pickup[:10], zone, fare))
    partitions = defaultdict(list)
    for date, zone, fare in silver:
        partitions[date].append(fare)
    silver_total = sum(f for _, _, f in silver)
    print(f"Stage 2 Clean (Glue): {len(bronze)} -> {len(silver)} silver trips "
          f"({dupes} duplicates, {invalid} invalid fares removed)")
    for date in sorted(partitions):
        print(f"  silver partition pickup_date={date}: {len(partitions[date])} trips, "
              f"{money(sum(partitions[date]))}")

    # Stage 3 -- Gold: Athena CTAS-style aggregation over silver.
    gold = {date: (len(fares), sum(fares)) for date, fares in sorted(partitions.items())}
    gold_total = sum(total for _, total in gold.values())
    print(f"Stage 3 Gold (Athena CTAS): {len(gold)} daily rows, total {money(gold_total)}")

    # Stage 4 -- Load: Redshift COPY-style load. Overwrite, never append:
    # delete the partitions being loaded, then insert (Day 13 idempotency).
    warehouse.execute("CREATE TABLE IF NOT EXISTS gold_daily_revenue "
                      "(pickup_date TEXT, trips INT, revenue_cents INT)")
    warehouse.executemany("DELETE FROM gold_daily_revenue WHERE pickup_date = ?",
                          [(d,) for d in gold])
    warehouse.executemany("INSERT INTO gold_daily_revenue VALUES (?, ?, ?)",
                          [(d, n, t) for d, (n, t) in gold.items()])
    wh_rows, wh_total = warehouse.execute(
        "SELECT count(*), sum(revenue_cents) FROM gold_daily_revenue").fetchone()
    print(f"Stage 4 Load (Redshift COPY): {wh_rows} gold rows in warehouse, total {money(wh_total)}")

    # Stage 5 -- Reconcile: one total, three engines, or fail loudly.
    assert silver_total == gold_total == wh_total == EXPECTED_CENTS, (
        silver_total, gold_total, wh_total)
    print(f"Stage 5 Reconcile: silver {money(silver_total)} == gold {money(gold_total)} "
          f"== warehouse {money(wh_total)}  OK")
    return gold


def cost_model() -> None:
    # us-east-1 list prices, verified December 2026 (see article):
    # S3 Standard $0.023/GB-month; Glue 6.0 $0.308/DPU-hour;
    # Athena $5.00/TB scanned; Redshift Serverless $0.375/RPU-hour
    # + managed storage $0.024/GB-month; Step Functions Standard
    # $0.025/1,000 transitions, 4,000 free/month.
    print("\nMonthly cost model (daily pipeline, us-east-1 list):")
    s3 = 1024 * 0.023                       # 1 TB lake: bronze + silver + gold
    glue = 10 * 0.5 * 30 * 0.308            # 10 DPU, 30 min/day
    athena = 0.05 * 30 * 5.00               # analysts scan 50 GB/day of gold
    steps = max(0, 13 * 30 - 4000) / 1000 * 0.025  # 13 transitions/run, daily
    print(f"  S3 Standard, 1 TB lake:            ${s3:7.2f}")
    print(f"  Glue 6.0, 10 DPU x 30 min/day:     ${glue:7.2f}")
    print(f"  Athena, 50 GB scanned/day:         ${athena:7.2f}")
    print(f"  Step Functions, 13 transitions/day:${steps:7.2f}  (inside 4,000 free)")
    lake_only = s3 + glue + athena + steps
    print(f"  Lake-only total (Athena serving):  ${lake_only:7.2f}/month")
    redshift = 4 * 2 * 30 * 0.375 + 100 * 0.024  # 4 RPU active 2 h/day, 100 GB RMS
    print(f"  + Redshift Serverless, 4 RPU x 2 active h/day + 100 GB storage: ${redshift:.2f}")
    print(f"  With warehouse serving:            ${lake_only + redshift:7.2f}/month")
    print("  Idle cost of every line above except S3 storage: $0.")


def main() -> None:
    warehouse = sqlite3.connect(":memory:")
    print("Run 1 (first execution):")
    run_pipeline(warehouse)
    print("\nRun 2 (idempotent rerun, same input):")
    run_pipeline(warehouse)
    rows, total = warehouse.execute(
        "SELECT count(*), sum(revenue_cents) FROM gold_daily_revenue").fetchone()
    print(f"After rerun: warehouse still {rows} rows, {money(total)} (overwrite, not append)")
    cost_model()


if __name__ == "__main__":
    main()
```

Run it:

```
$ python3 pipeline_local.py
Run 1 (first execution):
Stage 1 Land (S3 bronze): 13 raw rows landed, nothing filtered
Stage 2 Clean (Glue): 13 -> 9 silver trips (2 duplicates, 2 invalid fares removed)
  silver partition pickup_date=2026-11-01: 4 trips, $54.50
  silver partition pickup_date=2026-11-02: 3 trips, $57.50
  silver partition pickup_date=2026-11-03: 2 trips, $25.50
Stage 3 Gold (Athena CTAS): 3 daily rows, total $137.50
Stage 4 Load (Redshift COPY): 3 gold rows in warehouse, total $137.50
Stage 5 Reconcile: silver $137.50 == gold $137.50 == warehouse $137.50  OK

Run 2 (idempotent rerun, same input):
Stage 1 Land (S3 bronze): 13 raw rows landed, nothing filtered
Stage 2 Clean (Glue): 13 -> 9 silver trips (2 duplicates, 2 invalid fares removed)
  silver partition pickup_date=2026-11-01: 4 trips, $54.50
  silver partition pickup_date=2026-11-02: 3 trips, $57.50
  silver partition pickup_date=2026-11-03: 2 trips, $25.50
Stage 3 Gold (Athena CTAS): 3 daily rows, total $137.50
Stage 4 Load (Redshift COPY): 3 gold rows in warehouse, total $137.50
Stage 5 Reconcile: silver $137.50 == gold $137.50 == warehouse $137.50  OK
After rerun: warehouse still 3 rows, $137.50 (overwrite, not append)

Monthly cost model (daily pipeline, us-east-1 list):
  S3 Standard, 1 TB lake:            $  23.55
  Glue 6.0, 10 DPU x 30 min/day:     $  46.20
  Athena, 50 GB scanned/day:         $   7.50
  Step Functions, 13 transitions/day:$   0.00  (inside 4,000 free)
  Lake-only total (Athena serving):  $  77.25/month
  + Redshift Serverless, 4 RPU x 2 active h/day + 100 GB storage: $92.40
  With warehouse serving:            $ 169.65/month
  Idle cost of every line above except S3 storage: $0.
```

That output is real — this exact script was run to produce it.

## Read the output like a project review

- **The total survives every engine change.** Silver says $137.50, Athena's gold says $137.50, the warehouse says $137.50, and the script asserts all three before printing OK. Three engines, three storage layouts, one number. In production the expected total comes from a control file or the source system rather than a constant, but the shape is identical: disagreement fails the run, loudly, before anything downstream consumes it.
- **The cleaning is accounted for, not silent.** Stage 2 reports exactly what it removed — 2 duplicates, 2 invalid fares — and the partition lines show where the survivors landed: $54.50, $57.50, $25.50 across the three dates. A stage that drops rows without counting them is a stage that will one day drop the wrong rows without anyone noticing.
- **The rerun is boring, which is the point.** Run 2 overwrites the same partitions and the warehouse still holds 3 rows and $137.50. An append-based load would have doubled gold to $275.00 on the second execution — the classic pipeline incident, prevented by one habit applied at every stage.
- **Compute is the bill; storage and orchestration are rounding errors.** Glue is $46.20 of the $77.25 lake-only total, S3 is $23.55, Athena is $7.50, and orchestration is free at this scale. If this pipeline's bill ever surprises you, the surprise will be a Glue job that grew workers or runtime, or an Athena query scanning silver instead of gold — not the state machine.

Three checks to do yourself: change one fare in `BRONZE` and watch the reconcile assertion fail the run instead of publishing a wrong total. Change the Glue line to the older $0.44 DPU rate and see the monthly total move — then decide whether your real jobs are pinned to a current runtime. And raise the Athena scan to 500 GB a day: at $75.00 a month it starts arguing with the $92.40 warehouse line, which is Day 10's break-even arriving from the other direction.

## Checks before you call the pipeline done

- **Replay from bronze.** Delete silver and gold, rerun, and reconcile. If the rebuild needs anything that only existed downstream, bronze was not really bronze.
- **Prove the rerun and the backfill.** Same input twice, same total; one old date rerun, only that date's partitions change. Test both before the first real incident asks you to.
- **Gate on reconciliation, alert on the execution.** Totals disagreeing, empty input, or a failed execution pages a human. A retried task that recovered does not.
- **Price every line, including the idle ones.** Storage bills while you sleep; serverless compute does not. Know which of your lines is which before the first invoice teaches you.
- **Leave out the services the problem does not need.** No stream, no Kinesis. No transform that outgrows Glue, no EMR. A smaller diagram is a cheaper, calmer system.

Tomorrow, Day 15: Azure Data Factory + Synapse — the same pipeline shape in a different cloud, and what changes when the orchestrator and the warehouse come from Microsoft.
