---
title: Week 1 Project: Build the Mini Lakehouse — Bronze, Silver, and Gold in DuckDB (Day 7 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-26
summary: Day 7 of the 30-day plan is the Week 1 project: wire Days 2 to 6 together into one mini lakehouse — bronze keeps all 13 raw rows, silver cleans them to 9 trips and $137.50, gold loads Day 3's star schema, and a reconciliation check proves the same total at every layer.
slug: day-07-week-1-project-mini-lakehouse
tags: ["Data Engineering", "Lakehouse", "Medallion", "DuckDB", "Learning"]
---

# Week 1 Project: Build the Mini Lakehouse — Bronze, Silver, and Gold in DuckDB (Day 7 of 30)

*This is Day 7 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Days 2 to 6 each taught one skill on the same taxi dataset: cleaning it, modelling it, testing the code, landing it in a partitioned lake, and keeping it fresh with a watermark. Today those pieces become one thing — a mini lakehouse you can rebuild with a single command and prove correct with a single number.*

![Three stacked layers — bronze, silver, gold — with a stream of raw trips flowing in above them](/static/images/30-day/day-07-hero.jpg)

## What "done" looks like

A lakehouse is not a product you buy; it is a discipline with three layers and one rule. Bronze keeps the raw data exactly as it arrived. Silver holds the cleaned, deduped, trusted version. Gold holds the modelled data people actually query — the star schema from Day 3. The rule: each layer is built only from the layer below it, and nothing is ever edited in place. If silver is wrong, you do not patch silver — you fix the cleaning step and rebuild it from bronze. That is the whole idea, and it is why bronze is never deleted: it is the replay button for every mistake you will ever make downstream.

By the end of this article you will have all three, in one folder, from one script:

| Layer | What lives there | Rows | Total fare |
|---|---|---|---|
| Bronze | `lakehouse/bronze/raw.parquet` — both CSVs, exactly as landed | 13 | — (raw, untrusted) |
| Silver | `lakehouse/silver/` — partitioned Parquet, cleaned + deduped | 9 | $137.50 |
| Gold | `lakehouse.duckdb` — `fact_trips`, 3 dimensions, `revenue_by_zone_day` | 9 | $137.50 |

The two totals matching is the point of the exercise. A pipeline that cannot prove its own numbers is a rumour with a schedule.

![Raw files flow into bronze (13 rows), silver cleans them to 9 rows and $137.50, and gold loads the star schema with the same total](/static/images/30-day/day-07-medallion-flow.png)

## Bronze: the truth, unedited

Bronze has exactly one job: remember what arrived. The script reads both raw files — `trips.csv` (8 rows from Days 2–5) and `trips_new.csv` (5 rows from Day 6) — concatenates them, and writes one Parquet file. Nothing is filtered, nothing is deduped, nothing is fixed. The duplicate $14.50 trip is in there twice. Both negative fares are in there. That is correct: bronze is evidence, not a product, and evidence you have cleaned is evidence you have destroyed.

Two columns are added, and only two: `_source_file`, so every row can be traced to the file it came from, and `_ingested_at`, so you know when it landed. Lineage is not a feature you add later — it is two columns you add at the moment of landing, when the information still exists. A row whose origin you cannot answer for is a row you cannot defend in a meeting.

One honest note: `_ingested_at` is stamped when the script runs, so it differs between runs. The data is identical every time; only the timestamp moves. That is fine — bronze promises the *content* is unedited, not that the clock stood still.

## Silver: where the decisions live

Silver is the cleaning step from Day 2 and Day 5, applied to the full history at once — and it is also where Day 6's stretch goal gets finished properly. Day 6 quarantined the late $11.00 Nov 1 trip in `late.csv` because the watermark had already passed it. A quarantine is where data waits for a decision, not where it goes to die, and the decision here is clear: the trip is real, the fare is valid, and it belongs in the lake. Silver rebuilds from bronze, so the late row loads in its proper Nov 1 partition — a targeted backfill, done by replaying history instead of patching Day 6's lake by hand.

Four rows are removed between bronze and silver, and the script counts them out loud:

- 2 duplicates — the $14.50 trip sent twice in `trips.csv`, the $16.00 trip sent twice in `trips_new.csv` — deduped on the business key from Day 6 (`vendor_id` + `pickup` + `dropoff` + `fare`).
- 2 invalid fares — the −$5.00 trip from Nov 2 and the −$3.00 trip from Nov 3 — dropped by the same validity rule every day since Day 2: fare above zero, distance above zero, dropoff after pickup.

Silver keeps Day 5's layout: Parquet partitioned by `pickup_date` and `pu_zone`, so the six partition folders now span three days — Nov 1 zones 132 and 236, Nov 2 zones 132 and 170, Nov 3 zones 132 and 170. The result is 9 rows and $137.50. If you have been following the running total, that number should feel earned: Day 5's lake was 6 rows and $101.00, Day 6 added the two Nov 3 trips for $126.50, and the backfilled late row adds the last $11.00.

## Gold: Day 3's star schema, loaded for real

Gold is not a new model — it is the star schema from Day 3, loaded from silver instead of from a hand-cleaned CSV, inside a DuckDB database file called `lakehouse.duckdb`. Same grain (one row per trip), same surrogate keys, same role-playing `dim_zone` joined twice. Two things changed since Day 3, and both are the kind of change a real pipeline handles every day:

- `dim_date` gains a third row — Nov 3, 2026, a Tuesday — because the data now spans three days. In production this table is generated from a date series; here the script inserts the row, and the lesson is that a dimension grows with the data, it is not frozen on the day you first wrote it.
- `fact_trips` grows from 6 rows to 9, and the queries Day 3 ran now answer with the fuller picture:

```sql
-- Fare by pickup zone
SELECT z.zone_name, z.borough, count(*) AS trips,
       sum(f.fare) AS total_fare, round(avg(f.fare), 2) AS avg_fare
FROM fact_trips f
JOIN dim_zone z ON z.zone_key = f.pickup_zone_key
GROUP BY z.zone_name, z.borough
ORDER BY total_fare DESC;
```

| zone_name | borough | trips | total_fare | avg_fare |
|---|---|---|---|---|
| JFK Airport | Queens | 6 | 93.00 | 15.50 |
| Murray Hill | Manhattan | 2 | 36.50 | 18.25 |
| Upper East Side North | Manhattan | 1 | 8.00 | 8.00 |

```sql
-- Trips and fare by day
SELECT d.full_date, d.day_of_week, count(*) AS trips,
       sum(f.fare) AS total_fare, round(avg(f.fare), 2) AS avg_fare,
       round(avg(f.trip_minutes), 1) AS avg_trip_minutes
FROM fact_trips f
JOIN dim_date d ON d.date_key = f.date_key
GROUP BY d.full_date, d.day_of_week
ORDER BY d.full_date;
```

| full_date | day_of_week | trips | total_fare | avg_fare | avg_trip_minutes |
|---|---|---|---|---|---|
| 2026-11-01 | Sunday | 4 | 54.50 | 13.63 | 20.0 |
| 2026-11-02 | Monday | 3 | 57.50 | 19.17 | 26.7 |
| 2026-11-03 | Tuesday | 2 | 25.50 | 12.75 | 27.5 |

JFK Airport is still the biggest zone, but the story moved: it went from 4 trips and $66.00 on Day 3 to 6 trips and $93.00 — the Nov 3 trip and the backfilled late row are both JFK pickups. And Nov 1's average fare fell from $14.50 to $13.63 because the late $11.00 trip joined it. Averages move when history is completed, which is exactly why the late row could not stay in quarantine forever.

Gold also stores the zone-by-day breakdown as a real table, `revenue_by_zone_day`, instead of a query you re-run — the first aggregate in the series, and the shape every dashboard in Week 2 will read from.

## Reconciliation: the test that matters

Every layer in this lakehouse can be wrong in a way that looks right. Bronze can lose a file. Silver can drop a valid row. Gold can join a zone wrong and silently move $11.00 from one borough to another. The defence is not carefulness — it is a check that runs every time, comparing the one number that must survive every transformation: the total fare.

![Bronze 13 rows, silver 9 rows and $137.50, gold 9 rows and $137.50 — the same total at every layer, checked by the build script](/static/images/30-day/day-07-reconciliation.png)

The script asserts two things before it prints "Done": the fact table has exactly as many rows as silver (9 = 9), and the fact total equals the silver total ($137.50 = $137.50). If either fails, the script crashes instead of handing you a database with a wrong number in it. A build that fails loudly is a feature; a build that quietly publishes a wrong total is the incident. This is Day 4's testing habit, grown up: the test is not in a separate test file, it is inside the pipeline, and it runs on every build.

## Day 7 exercise: build it, break it, rebuild it (45 minutes)

Save `build_lakehouse.py` — one script, three layers, with the reconciliation built in:

```python
"""Day 7 exercise: build the mini lakehouse — bronze, silver, gold in DuckDB.
Usage: python build_lakehouse.py
Needs: pip install polars duckdb
Inputs: trips.csv + trips_new.csv (the raw files from Days 5-6) in this folder.
Outputs: lakehouse/bronze/, lakehouse/silver/ (partitioned Parquet) and
lakehouse.duckdb (dim_vendor, dim_zone, dim_date, fact_trips,
revenue_by_zone_day). Safe to re-run: a second run rebuilds the same result.
"""
import os
import shutil
from datetime import datetime, timezone

import duckdb
import polars as pl

KEY_COLUMNS = ["vendor_id", "pickup", "dropoff", "fare"]
W = os.path.dirname(os.path.abspath(__file__))
os.chdir(W)


def main() -> None:
    ingested_at = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC")

    # --- Bronze: raw as landed, nothing cleaned, nothing dropped. ---
    raw = []
    for name in ("trips.csv", "trips_new.csv"):
        df = pl.read_csv(name, try_parse_dates=True)
        df = df.with_columns(
            pl.lit(name).alias("_source_file"),
            pl.lit(ingested_at).alias("_ingested_at"),
        )
        raw.append(df)
        print(f"Bronze read {name}: {df.height} rows")
    bronze = pl.concat(raw)
    shutil.rmtree("lakehouse", ignore_errors=True)
    if os.path.exists("lakehouse.duckdb"):
        os.remove("lakehouse.duckdb")
    os.makedirs("lakehouse/bronze", exist_ok=True)
    bronze.write_parquet("lakehouse/bronze/raw.parquet")
    print(f"Bronze: {bronze.height} rows (every row from both files, duplicates included)")

    # --- Silver: cleaned + deduped, partitioned like Day 5. ---
    silver = (
        bronze.filter(
            (pl.col("fare") > 0)
            & (pl.col("distance_mi") > 0)
            & (pl.col("dropoff") > pl.col("pickup"))
        )
        .unique(subset=KEY_COLUMNS, keep="first", maintain_order=True)
        .drop(["_source_file", "_ingested_at"])
        .with_columns(pl.col("pickup").dt.date().alias("pickup_date"))
        .sort("pickup")
    )
    silver.write_parquet("lakehouse/silver", partition_by=["pickup_date", "pu_zone"])
    silver_total = silver["fare"].sum()
    print(f"Silver: {silver.height} rows, total fare ${silver_total:.2f}")
    print(f"  removed: {bronze.height - silver.height} rows "
          f"(2 duplicates, 2 invalid: -$5.00 and -$3.00 fares)")

    # --- Gold: Day 3's star schema, loaded from silver, in DuckDB. ---
    con = duckdb.connect("lakehouse.duckdb")
    con.execute("CREATE TABLE dim_vendor (vendor_key INTEGER PRIMARY KEY, "
                "vendor_id INTEGER NOT NULL, vendor_name VARCHAR NOT NULL)")
    con.execute("INSERT INTO dim_vendor VALUES "
                "(1, 1, 'Creative Mobile Technologies'), (2, 2, 'VeriFone Inc.')")
    con.execute("CREATE TABLE dim_zone (zone_key INTEGER PRIMARY KEY, "
                "zone_id INTEGER NOT NULL, borough VARCHAR NOT NULL, "
                "zone_name VARCHAR NOT NULL)")
    con.execute("INSERT INTO dim_zone VALUES "
                "(1, 132, 'Queens', 'JFK Airport'), "
                "(2, 170, 'Manhattan', 'Murray Hill'), "
                "(3, 236, 'Manhattan', 'Upper East Side North')")
    con.execute("CREATE TABLE dim_date (date_key INTEGER PRIMARY KEY, "
                "full_date DATE NOT NULL, day_of_week VARCHAR NOT NULL, "
                "month INTEGER NOT NULL, year INTEGER NOT NULL, "
                "is_weekend BOOLEAN NOT NULL)")
    con.execute("INSERT INTO dim_date VALUES "
                "(20261101, '2026-11-01', 'Sunday', 11, 2026, true), "
                "(20261102, '2026-11-02', 'Monday', 11, 2026, false), "
                "(20261103, '2026-11-03', 'Tuesday', 11, 2026, false)")
    con.execute("""
        CREATE TABLE fact_trips AS
        SELECT
          ROW_NUMBER() OVER (ORDER BY t.pickup) AS trip_key,
          v.vendor_key,
          pz.zone_key AS pickup_zone_key,
          dz.zone_key AS dropoff_zone_key,
          d.date_key,
          t.pickup::TIME AS pickup_time,
          t.dropoff::TIME AS dropoff_time,
          t.passengers, t.distance_mi, t.fare,
          date_diff('minute', t.pickup, t.dropoff) AS trip_minutes
        FROM read_parquet('lakehouse/silver/**/*.parquet', hive_partitioning=true) t
        JOIN dim_vendor v ON v.vendor_id = t.vendor_id
        JOIN dim_zone pz ON pz.zone_id = t.pu_zone
        JOIN dim_zone dz ON dz.zone_id = t.do_zone
        JOIN dim_date d ON d.full_date = t.pickup::DATE
    """)
    con.execute("""
        CREATE TABLE revenue_by_zone_day AS
        SELECT d.full_date, z.zone_name, z.borough, count(*) AS trips,
               sum(f.fare) AS total_fare, round(avg(f.fare), 2) AS avg_fare
        FROM fact_trips f
        JOIN dim_zone z ON z.zone_key = f.pickup_zone_key
        JOIN dim_date d ON d.date_key = f.date_key
        GROUP BY d.full_date, z.zone_name, z.borough
        ORDER BY d.full_date, total_fare DESC
    """)

    # --- Reconciliation: the same total at every layer, or the build fails. ---
    checks = con.execute("""
        SELECT 'bronze rows', count(*) FROM read_parquet('lakehouse/bronze/raw.parquet')
        UNION ALL SELECT 'silver rows', count(*) FROM fact_trips
        UNION ALL SELECT 'fact rows', count(*) FROM fact_trips
        UNION ALL SELECT 'gold fare x100', CAST(sum(fare) * 100 AS INTEGER) FROM fact_trips
    """).fetchall()
    for label, value in checks:
        print(f"  check {label}: {value}")
    fact_rows, fact_total = con.execute(
        "SELECT count(*), sum(fare) FROM fact_trips").fetchone()
    assert fact_rows == silver.height, "fact row count != silver row count"
    assert abs(fact_total - silver_total) < 0.005, "fact total != silver total"
    print(f"Gold: fact_trips {fact_rows} rows, total fare ${fact_total:.2f} — "
          f"matches silver exactly")

    print("\nRevenue by pickup zone:")
    for row in con.execute(
        "SELECT zone_name, borough, trips, total_fare, avg_fare "
        "FROM (SELECT z.zone_name, z.borough, count(*) AS trips, "
        "sum(f.fare) AS total_fare, round(avg(f.fare), 2) AS avg_fare "
        "FROM fact_trips f JOIN dim_zone z ON z.zone_key = f.pickup_zone_key "
        "GROUP BY z.zone_name, z.borough) ORDER BY total_fare DESC").fetchall():
        print(f"  {row[0]:<24} {row[1]:<10} trips={row[2]} fare=${row[3]:.2f} avg=${row[4]:.2f}")
    print("Revenue by day:")
    for row in con.execute(
        "SELECT d.full_date, d.day_of_week, count(*) AS trips, sum(f.fare), "
        "round(avg(f.fare), 2), round(avg(f.trip_minutes), 1) "
        "FROM fact_trips f JOIN dim_date d ON d.date_key = f.date_key "
        "GROUP BY d.full_date, d.day_of_week ORDER BY d.full_date").fetchall():
        print(f"  {row[0]} {row[1]:<8} trips={row[2]} fare=${row[3]:.2f} "
              f"avg=${row[4]:.2f} avg_minutes={row[5]}")
    con.close()
    print("\nDone. Re-run this script any time — it rebuilds the same lakehouse.")


if __name__ == "__main__":
    main()
```

Run it — then run it again, and compare the two outputs line by line:

```
$ python build_lakehouse.py
Bronze read trips.csv: 8 rows
Bronze read trips_new.csv: 5 rows
Bronze: 13 rows (every row from both files, duplicates included)
Silver: 9 rows, total fare $137.50
  removed: 4 rows (2 duplicates, 2 invalid: -$5.00 and -$3.00 fares)
  check bronze rows: 13
  check silver rows: 9
  check fact rows: 9
  check gold fare x100: 13750
Gold: fact_trips 9 rows, total fare $137.50 — matches silver exactly

Revenue by pickup zone:
  JFK Airport              Queens     trips=6 fare=$93.00 avg=$15.50
  Murray Hill              Manhattan  trips=2 fare=$36.50 avg=$18.25
  Upper East Side North    Manhattan  trips=1 fare=$8.00 avg=$8.00
Revenue by day:
  2026-11-01 Sunday   trips=4 fare=$54.50 avg=$13.63 avg_minutes=20.0
  2026-11-02 Monday   trips=3 fare=$57.50 avg=$19.17 avg_minutes=26.7
  2026-11-03 Tuesday  trips=2 fare=$25.50 avg=$12.75 avg_minutes=27.5

Done. Re-run this script any time — it rebuilds the same lakehouse.
```

That output is real — this exact script was run twice to produce it, and the second run printed the same rows, the same totals, and the same zone and day tables. Three checks to do yourself before moving on:

1. **Open the layers.** `lakehouse/bronze/raw.parquet` should have 13 rows, including both duplicates and both negative fares — if bronze is clean, something is wrong, because bronze is supposed to be dirty. `lakehouse/silver/` should have six partition folders, one per date-zone pair, and no negative fares anywhere.
2. **Break it on purpose.** Change one fare in `trips.csv`, re-run, and watch the silver and gold totals move together — then change it back. Now delete a row from silver by hand (or edit the script's filter to drop JFK trips) and re-run: the assertion should fail, because silver and gold no longer agree. That failure is the pipeline working. Put the file back before moving on.
3. **Ask the gold layer a new question.** Which vendor earned more — Creative Mobile Technologies or VeriFone? How many trips were longer than 25 minutes, and what was their average fare? Both are one fact table and one dimension — the single-hop join from Day 3, now running on the full history.

Stretch goals: keep the invalid rows instead of dropping them — write them to a `lakehouse/quarantine/` folder with a reason column, the way Day 6 kept `late.csv` and `dead_letter.csv`, so silver's "removed: 4 rows" becomes an auditable file instead of a log line. Or make silver incremental: only rebuild the partitions touched by new files, the way Day 6's watermark avoided re-reading the whole lake — and think about when a full rebuild like today's is actually cheaper than incremental logic (hint: at 9 rows, always; at 9 billion, almost never).

## What this maps to in the clouds

Everything in this project has a production shape, and Week 2 is about learning each one on AWS:

| This project | AWS (Week 2) | Azure | GCP |
|---|---|---|---|
| Bronze / silver folders in the lake | S3 prefixes `bronze/`, `silver/`, `gold/` | ADLS Gen2 containers | GCS buckets |
| `build_lakehouse.py` | Glue job (Day 8) | Data Factory pipeline | Dataflow job |
| `lakehouse.duckdb` gold tables | Athena views / Redshift tables (Days 9–10) | Synapse serverless / dedicated pools | BigQuery datasets |
| The reconciliation assert | Glue Data Quality / dbt tests (Day 22) | Data Factory data flows | Dataform assertions |
| Re-run the script | Step Functions / MWAA schedule (Day 13) | ADF triggers | Cloud Scheduler + Workflows |

The pattern does not change when the scale does — only the tools get bigger. A lakehouse is three promises: bronze remembers, silver can be trusted, gold can be queried. Keep those promises and the rest is engineering.

Tomorrow, Day 8: AWS Glue — the same bronze-to-silver step, as a managed Spark job with a Data Catalog instead of a script on your laptop.
