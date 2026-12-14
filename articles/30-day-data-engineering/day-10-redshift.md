---
title: Amazon Redshift — RA3 vs Serverless, Distribution Styles, and Sort Keys (Day 10 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-14
summary: Day 10 moves the gold table into a warehouse: Redshift loads data into columnar slices, and two physical design choices — how rows are distributed across slices and how they are sorted inside them — decide whether joins shuffle across the network and whether date filters skip whole blocks, with RA3 vs Serverless as the billing decision on top.
slug: day-10-redshift
tags: ["Data Engineering", "AWS Redshift", "SQL", "Learning"]
---

# Amazon Redshift — RA3 vs Serverless, Distribution Styles, and Sort Keys (Day 10 of 30)

*This is Day 10 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 9 queried the lake in place with Athena and built a gold table with CTAS. Athena's bargain is beautiful for occasional questions: no warehouse, pay per byte scanned. But run the same dashboard a hundred times a day and the per-query tax becomes the budget. Today the gold layer gets a home: Amazon Redshift, where the data is loaded once, laid out deliberately, and queried at warehouse speed — if you get two physical design choices right.*

![A lake table loads into warehouse slices, one slice glowing hot with most of the rows, feeding a fast dashboard query](/static/images/30-day/day-10-hero.png)

## What Redshift is: a columnar warehouse that owns its layout

Amazon Redshift is a fully managed, columnar, massively parallel processing (MPP) data warehouse. A leader node plans queries and compute capacity executes them across **slices** — the parallel units that each hold a portion of every table and process their portion at the same time. Unlike Athena, Redshift *loads* data into its own managed storage (Redshift Managed Storage, RMS, backed by S3 with a local cache on RA3 nodes) and keeps it there in columnar form, compressed and sorted the way you tell it to.

That ownership is the whole trade. Athena reads whatever layout the lake happens to have and charges you for the bytes. Redshift lets you choose the layout — and then holds you responsible for it. Two choices dominate everything else:

- **Distribution style** — which slice each row lives on. This decides whether a join happens locally on each slice or shuffles rows across the network.
- **Sort key** — the physical order of rows inside each slice. This decides whether a filter reads a few blocks or all of them, through **zone maps**: per-block min/max metadata that lets Redshift skip blocks that cannot match.

Get both right and queries are fast and boring. Get either wrong and the warehouse is an expensive way to run slow SQL. The exercise measures both on the 9-trip lake, so the mechanics are visible before the scale is real.

## RA3 vs Serverless: rent nodes, or rent RPU-hours

Redshift comes in two billing shapes, and the SQL is the same either way.

**Provisioned RA3** is the classic cluster: you pick a node type and count (ra3.xlplus, ra3.4xlarge, ra3.16xlarge), compute is billed per node-hour while the cluster runs, and storage is billed separately as managed storage — $0.024 per GB-month in us-east-1 on AWS's pricing page, so 1 TB of warehouse data costs about $24.58 a month. RA3's point is the decoupling: compute scales by adding nodes, storage scales by storing more, and neither forces the other. You can pause a provisioned cluster and pay only for backup storage while paused, which suits dev/test clusters that work office hours. The cost of provisioned is the standing bill: a cluster left running overnight bills overnight, whether or not anyone queries it.

**Redshift Serverless** removes the cluster. Capacity is measured in Redshift Processing Units (RPUs, 16 GB of memory each), base capacity adjustable from 4 to 1024 RPUs, billed per second with a 60-second minimum, and only while the warehouse is active. AWS's pricing page puts the floor at $1.50 per hour — that is the 4-RPU base, so the unit price is $0.375 per RPU-hour. Storage is the same managed-storage rate. Concurrency scaling and Spectrum-style S3 querying are included rather than billed separately, and you can cap spend with Max RPU-hours limits.

The decision is mostly about idle time. A workload that queries hard for three hours and sleeps for twenty-one is Serverless-shaped: 32 RPUs for 3 active hours costs 32 × $0.375 × 3 = **$36.00 a day**, and the other 21 hours cost nothing in compute. A workload that runs steady dashboards and ETL around the clock can make provisioned RA3 cheaper per query — especially with reserved pricing — at the price of owning capacity decisions: node count, pause schedules, workload management queues. For a first warehouse, Serverless is the honest default; move to provisioned when the bill proves the workload is steady, not before.

## Distribution styles: where rows live decides what joins cost

Every Redshift table has a distribution style. There are three that matter:

| Style | How rows are placed | Use it for | The trap |
|---|---|---|---|
| `KEY` (`DISTKEY`) | Rows with the same key value hash to the same slice | Large fact tables, on their most common join key | A skewed key makes one slice hot while others idle |
| `ALL` | A full copy of the table on every slice | Small dimension tables joined constantly | Write amplification; only sane for small tables |
| `EVEN` | Round-robin across slices | Tables with no obvious join key, or staging | Balanced storage, but every join shuffles |

The design rule is co-location: if `fact_trips` is distributed by `pu_zone` and `dim_zone` is distributed by `zone_id`, then every trip row already sits on the same slice as its zone row, and the join executes locally on each slice with zero network traffic. Change the fact table to `EVEN` and the same join must move rows to meet their matches — in the exercise, 8 of 9 fact rows shuffle. At 9 rows that is a rounding error; at 900 million rows the shuffle *is* the query time, and it is also the reason "the warehouse is slow" so often means "the distribution is wrong."

`ALL` is the cheat code for small dimensions: replicate the 3-row zone table to every slice and any fact distribution joins locally. The exercise shows the arithmetic — 3 rows × 4 slices = 12 copies — and the limit: replicate a 3-row table happily, a 30-million-row table never. The standard pattern is fact tables on `KEY` (their main join key), small dimensions on `ALL`, large dimensions on `KEY` matching the fact.

Skew is the `KEY` trap, and the taxi data demonstrates it honestly: zone 132 has 6 of 9 trips, so `DISTKEY(pu_zone)` puts 6 rows on one slice, 3 on another, and leaves two slices empty. The join is free, but two slices do all the work. In production you would weigh that against the alternative — a higher-cardinality key, or `EVEN` plus accepting the shuffle — using the actual value distribution, not hope. Redshift's own `DISTSTYLE AUTO` will make a first guess for you; knowing *why* it guessed is the skill.

![DISTKEY on pu_zone sends zone 132's six trips to one slice while two slices sit empty; EVEN balances rows but shuffles the join, and ALL replicates the small dimension everywhere](/static/images/30-day/day-10-distribution.png)

## Sort keys and zone maps: the filter that reads almost nothing

Inside each slice, rows are stored in blocks (1 MB each) in sort-key order, and Redshift keeps a **zone map** per block: the minimum and maximum value of each column in that block. A query filtering on the sort key can then skip any block whose range cannot contain the filter value — without reading the block at all.

With `SORTKEY(pickup_date)`, the exercise's Nov 1 query reads 2 of 3 blocks; the same rows in unsorted arrival order read all 3. Scale that shape up: a year of daily data sorted by date answers "yesterday" by reading roughly 1/365 of the blocks, while the unsorted table reads everything and discards afterwards. This is partition pruning from Day 9, rebuilt inside the warehouse: Athena prunes files by folder name, Redshift prunes blocks by zone map, and in both cases the filter column has to be the layout column for the magic to work.

Two sort-key details earn their keep. First, **compound sort keys** order by multiple columns in sequence — `(pickup_date, pu_zone)` serves date filters first and zone-within-date second, so put the column your filters use most often first. Second, sorting decays: new loads land in an unsorted region, and `VACUUM` re-sorts and reclaims space while `ANALYZE` refreshes the statistics the query planner uses. Auto-vacuum and auto-analyze handle the routine case on modern Redshift, but a table whose sort has badly decayed is a table whose zone maps have stopped helping — the symptom is a date query that quietly got slower over months.

## Loading: COPY, and the gold table lands

Data enters Redshift with `COPY`, the bulk loader that reads files from S3 in parallel across slices — the warehouse equivalent of Day 8's Glue write, in reverse. The Day 9 gold table loads like this (shown, not run: the exercise simulates the warehouse locally with DuckDB, and the totals are the real ones):

```sql
CREATE TABLE analytics.fact_trips (
  pickup_date DATE NOT NULL,
  pu_zone     INT  NOT NULL,
  fare_usd    DECIMAL(10,2)
)
DISTKEY (pu_zone)
SORTKEY (pickup_date);

CREATE TABLE analytics.dim_zone (
  zone_id   INT,
  zone_name VARCHAR(50)
)
DISTSTYLE ALL;

COPY analytics.fact_trips
FROM 's3://taxi-lake/gold/fact_trips/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftCopyRole'
FORMAT AS PARQUET;
```

Three habits separate a clean load from a painful one. Load in sort-key order when you can, so the data arrives nearly sorted and vacuum has little to fix. Load into a staging table and merge, rather than `COPY`ing straight into a table dashboards are reading. And reconcile after every load — row count and a control total against the source — because a warehouse that silently loaded 8 of 9 trips will answer every later question wrong with total confidence. The exercise does exactly this check: the warehouse total is $137.50, matching the lake to the cent.

Redshift also queries the lake in place: **Spectrum** (provisioned) and external tables (Serverless) run SQL over S3 files through the Glue Data Catalog — Day 8's catalog again — billed per byte scanned like Athena. The pattern that emerges in real stacks is lake for history and exploration, warehouse for the hot, repeated, dashboard-shaped questions, with the same catalog describing both.

## Athena vs Redshift: the break-even is a scan count

Day 9's pricing and today's make a clean comparison. Athena charges $5.00 per TB scanned, per query, forever. Redshift Serverless charges for capacity while active plus a small storage rent. The exercise prices one concrete workload — a dashboard scanning 200 GB per refresh, refreshed 100 times a day:

| | Athena | Redshift Serverless |
|---|---|---|
| Daily compute | 20 TB scanned × $5.00 = **$100.00/day** | 32 RPU × $0.375 × 3 active hrs = **$36.00/day** |
| Storage | S3 lake storage (already paid) | 1 TB RMS ≈ **$0.82/day** |
| Idle cost | $0 | $0 compute |
| Break-even | Wins below ~7.2 TB scanned/day | Wins above it — if queries repeat on loaded tables |

The honest caveats matter as much as the table. The Athena side assumes every refresh rescans 200 GB; Day 9's CTAS gold table would cut that scan to almost nothing, which is often the cheaper fix and needs no warehouse at all. The Redshift side assumes the loaded tables are well distributed and sorted, so 32 RPUs actually finish the work in 3 active hours; a skewed `DISTKEY` turns the same bill into slower queries. The warehouse earns its keep when the same questions repeat against the same data at concurrency Athena handles poorly — many simultaneous dashboard users, complex joins over loaded dimensions, predictable latency. One analyst asking occasional questions belongs on Athena. Fifty dashboards refreshing all day belong in Redshift, with the gold tables from Day 9 loaded by `COPY` and laid out on purpose.

![Sorted blocks carry min/max zone maps, so a Nov 1 filter reads the two blocks that can contain Nov 1 and skips the Nov 2-3 block entirely](/static/images/30-day/day-10-zonemaps.png)

## Day 10 exercise: distribute, sort, load, and price it (30 minutes)

Save `redshift_local.py` — it simulates Redshift's slices, distribution styles, join shuffles, and zone maps on the 9-trip lake, loads the warehouse tables, reconciles the total, and prices the Athena-vs-Redshift break-even:

```python
"""Day 10 exercise: Amazon Redshift, run locally.
Simulates the Redshift mechanics that decide performance, on the Day 7-9
lake (9 trips, $137.50):
  - Distribution: DISTKEY (hash pu_zone to 4 slices) vs EVEN (round-robin)
    vs DISTSTYLE ALL (replicate the small dim_zone table to every slice)
  - Join cost: co-located join moves 0 rows; EVEN fact + KEY dim shuffles
  - Sort keys + zone maps: sorted blocks let a date filter skip blocks
  - COPY-style load: gold_daily_revenue lands in the warehouse, reconciled
  - Cost model: Athena $5/TB scanned vs Redshift Serverless RPU-hours
    ($1.50/hr floor = 4 RPU, so $0.375/RPU-hour) + RMS $0.024/GB-month
Usage: python redshift_local.py
Needs: pip install duckdb
"""
import hashlib

import duckdb

# The 9 silver trips from Days 7-9: (pickup_date, pu_zone, fare_usd)
TRIPS = [
    ("2026-11-01", 132, 14.50),
    ("2026-11-01", 132, 21.00),
    ("2026-11-01", 236, 8.00),
    ("2026-11-01", 132, 11.00),
    ("2026-11-02", 132, 18.50),
    ("2026-11-02", 170, 27.00),
    ("2026-11-02", 132, 12.00),
    ("2026-11-03", 132, 16.00),
    ("2026-11-03", 170, 9.50),
]
DIM_ZONE = [(132, "Zone 132"), (170, "Zone 170"), (236, "Zone 236")]
SLICES = 4
BLOCK = 3  # rows per simulated 1 MB block (zone map granularity)


def slice_of(zone: int) -> int:
    """Redshift hashes the DISTKEY value; same value -> same slice."""
    return int(hashlib.sha256(str(zone).encode()).hexdigest(), 16) % SLICES


def main() -> None:
    print(f"Warehouse load (COPY from the lake): {len(TRIPS)} trips, ${sum(t[2] for t in TRIPS):.2f}")

    # --- Distribution: where do the rows live? ---
    key_counts = [0] * SLICES
    for _, zone, _ in TRIPS:
        key_counts[slice_of(zone)] += 1
    even_counts = [0] * SLICES
    for i in range(len(TRIPS)):
        even_counts[i % SLICES] += 1
    print("\nRows per slice (4 slices):")
    print(f"  DISTKEY(pu_zone): {key_counts}  <- zone 132 has 6 of 9 trips, so its slice is hot")
    print(f"  DISTSTYLE EVEN:   {even_counts}  <- balanced, but no join locality")
    print(f"  dim_zone DISTSTYLE ALL: {len(DIM_ZONE)} rows x {SLICES} slices = {len(DIM_ZONE) * SLICES} copies, join is local everywhere")

    # --- Join cost: rows that must move across the network ---
    shuffled = sum(1 for i, (_, zone, _) in enumerate(TRIPS) if i % SLICES != slice_of(zone))
    print("\nJoin trips x dim_zone, rows moved across the network:")
    print("  fact DISTKEY(pu_zone) + dim DISTKEY(zone_id): 0 rows moved (co-located)")
    print(f"  fact EVEN + dim KEY: {shuffled} of {len(TRIPS)} fact rows shuffled to reach their zone row")
    print("  fact DISTKEY(pu_zone) + dim ALL: 0 rows moved (dim is everywhere)")

    # --- Sort key + zone maps: blocks a date filter must read ---
    def blocks_touched(rows, target):
        touched = 0
        for i in range(0, len(rows), BLOCK):
            block = rows[i:i + BLOCK]
            lo, hi = min(r[0] for r in block), max(r[0] for r in block)
            if lo <= target <= hi:
                touched += 1
        return touched

    sorted_rows = sorted(TRIPS)
    unsorted_rows = [TRIPS[i] for i in (0, 4, 7, 1, 5, 8, 2, 3, 6)]
    total_blocks = (len(TRIPS) + BLOCK - 1) // BLOCK
    print(f"\nZone maps: query pickup_date = 2026-11-01, blocks of {BLOCK} rows ({total_blocks} blocks):")
    print(f"  SORTKEY(pickup_date): reads {blocks_touched(sorted_rows, '2026-11-01')} of {total_blocks} blocks")
    print(f"  unsorted (arrival order): reads {blocks_touched(unsorted_rows, '2026-11-01')} of {total_blocks} blocks")

    # --- The warehouse table: gold lands, total reconciles ---
    con = duckdb.connect()
    con.execute("CREATE TABLE fact_trips (pickup_date DATE, pu_zone INT, fare_usd DOUBLE)")
    con.executemany("INSERT INTO fact_trips VALUES (?, ?, ?)", TRIPS)
    con.execute("CREATE TABLE dim_zone (zone_id INT, zone_name VARCHAR)")
    con.executemany("INSERT INTO dim_zone VALUES (?, ?)", DIM_ZONE)
    print("\nRevenue by zone (the join the distribution was designed for):")
    for zone, trips, revenue in con.execute(
        "SELECT d.zone_name, count(*), sum(f.fare_usd) FROM fact_trips f "
        "JOIN dim_zone d ON f.pu_zone = d.zone_id GROUP BY ALL ORDER BY sum(f.fare_usd) DESC"
    ).fetchall():
        print(f"  {zone}: {trips} trips, ${revenue:.2f}")
    total = con.execute("SELECT sum(fare_usd) FROM fact_trips").fetchone()[0]
    print(f"  Warehouse total: ${total:.2f}  (lake total was $137.50)")

    # --- Cost: when does the warehouse beat per-query Athena? ---
    athena_per_tb = 5.00
    rpu_hour = 1.50 / 4  # $1.50/hr floor at 4 RPU base (AWS pricing page)
    print("\nCost model: a dashboard scanning 200 GB per refresh, 100 refreshes/day:")
    athena_day = 0.2 * 100 * athena_per_tb
    print(f"  Athena: 100 x 200 GB = 20 TB/day x $5.00 = ${athena_day:.2f}/day")
    serverless_day = 32 * rpu_hour * 3  # 32 RPU active 3 hrs/day
    storage_day = 1024 * 0.024 / 30  # 1 TB RMS at $0.024/GB-month
    print(f"  Redshift Serverless: 32 RPU x ${rpu_hour:.3f} x 3 active hrs = ${serverless_day:.2f}/day + 1 TB storage ${storage_day:.2f}/day")
    print(f"  Break-even: Athena wins below ~{serverless_day / athena_per_tb:.1f} TB scanned/day; the warehouse wins above it,")
    print("  and only if the queries repeat against loaded, sorted, co-located tables.")


if __name__ == "__main__":
    main()
```

Run it:

```
$ python redshift_local.py
Warehouse load (COPY from the lake): 9 trips, $137.50

Rows per slice (4 slices):
  DISTKEY(pu_zone): [0, 0, 6, 3]  <- zone 132 has 6 of 9 trips, so its slice is hot
  DISTSTYLE EVEN:   [3, 2, 2, 2]  <- balanced, but no join locality
  dim_zone DISTSTYLE ALL: 3 rows x 4 slices = 12 copies, join is local everywhere

Join trips x dim_zone, rows moved across the network:
  fact DISTKEY(pu_zone) + dim DISTKEY(zone_id): 0 rows moved (co-located)
  fact EVEN + dim KEY: 8 of 9 fact rows shuffled to reach their zone row
  fact DISTKEY(pu_zone) + dim ALL: 0 rows moved (dim is everywhere)

Zone maps: query pickup_date = 2026-11-01, blocks of 3 rows (3 blocks):
  SORTKEY(pickup_date): reads 2 of 3 blocks
  unsorted (arrival order): reads 3 of 3 blocks

Revenue by zone (the join the distribution was designed for):
  Zone 132: 6 trips, $93.00
  Zone 170: 2 trips, $36.50
  Zone 236: 1 trips, $8.00
  Warehouse total: $137.50  (lake total was $137.50)

Cost model: a dashboard scanning 200 GB per refresh, 100 refreshes/day:
  Athena: 100 x 200 GB = 20 TB/day x $5.00 = $100.00/day
  Redshift Serverless: 32 RPU x $0.375 x 3 active hrs = $36.00/day + 1 TB storage $0.82/day
  Break-even: Athena wins below ~7.2 TB scanned/day; the warehouse wins above it,
  and only if the queries repeat against loaded, sorted, co-located tables.
```

That output is real — this exact script was run to produce it. Three checks to do yourself before moving on:

1. **The total survived the load.** The warehouse answers $137.50, and the zone join splits it $93.00 / $36.50 / $8.00 — the same numbers Day 9's stretch goal produced from the lake. Lake, Athena, warehouse: three engines, one total. If your `COPY` total ever disagrees with the lake, stop and fix the load before trusting a single dashboard.
2. **Skew is visible, not theoretical.** `DISTKEY(pu_zone)` gives [0, 0, 6, 3] — two slices idle, one slice carrying two-thirds of the data, because zone 132 dominates. Change `SLICES` to 8 and rerun: the hot slice stays hot, because skew lives in the data, not the slice count. The fix is a different key or a different style, chosen from the value distribution.
3. **The break-even moves with the workload.** Change the dashboard to 10 refreshes a day and Athena wins at $10.00/day against Serverless's $36.82; change it to 500 refreshes and the warehouse wins by a factor of seven. There is no universal answer — there is your scan count, priced honestly both ways.

Stretch goal: add a second fact table, `fact_zone_daily`, distributed by `pu_zone` and sorted by `(pickup_date, pu_zone)`, load Day 9's gold daily revenue into it, and answer "revenue by zone per day" with a join that touches neither the lake nor a shuffle. Then price it as a Serverless workload at 8 RPUs and find the refresh count where it beats Athena's CTAS gold table.

Tomorrow, Day 11: EMR + Spark — distributed processing, and Spark SQL vs DataFrames on the same lake.
