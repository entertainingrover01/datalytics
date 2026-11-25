---
title: Ingestion Patterns: Batch vs Streaming, CDC, and the Watermark That Keeps a Lake Fresh (Day 6 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-25
summary: Day 6 of the 30-day plan turns the lake from a one-off landing into a pipeline that stays fresh: batch vs streaming, change data capture, idempotency, and retries — with an incremental load that adds two new trips, quarantines a late one, and loads zero rows when run twice.
slug: day-06-ingestion-patterns
tags: ["Data Engineering", "Ingestion", "CDC", "DuckDB", "Learning"]
---

# Ingestion Patterns: Batch vs Streaming, CDC, and the Watermark That Keeps a Lake Fresh (Day 6 of 30)

*This is Day 6 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 5 landed the taxi data in a partitioned lake: 6 clean rows, $101.00 in fares. Today the lake has to stay fresh. New trips keep arriving, the source sometimes sends the same row twice, and one row always shows up late. The question is not how to load data once — it is how to load it every day without ever counting a trip twice or silently dropping one.*

![A river of new trips flowing into a lake, with a gate that lets fresh water through and holds back water that arrived too late](/static/images/30-day/day-06-hero.jpg)

## Batch first, streaming when the business needs it

Almost every pipeline starts as a batch job: run on a schedule, read everything new since last time, write it to the lake, stop. The taxi sample has been batch all along — Days 2 to 5 each ran once, on demand. Batch is the right default for three reasons: it is simple to reason about (each run has a clear input and output), simple to re-run (just run it again), and simple to test (feed it a file, check the lake). Most reporting, most training data, most dashboards are batch, and nobody apologises for it.

Streaming earns its complexity only when waiting is expensive: fraud detection that must act in seconds, a ride-hailing surge price that must move now, an alert that must fire before the customer notices. A stream is not a faster batch — it is a different contract. A batch job can look at a whole day's data before deciding; a stream sees one event at a time, forever, with no end and no rewind button. State has to live somewhere (what have I seen so far?), order is never guaranteed (events arrive out of order), and "done" is a judgement call, not a fact.

| | Batch | Streaming |
|---|---|---|
| Trigger | Schedule or file arrival (hourly, daily) | Every event, as it arrives |
| Latency | Minutes to hours | Seconds or less |
| Re-run | Re-run the job over the same input | Replay from a checkpoint or the log — harder |
| Failure mode | A run fails; the next run retries it | The stream stalls; state must survive the restart |
| Natural tools | Airflow, Glue jobs, scheduled Python, dbt | Kafka, Kinesis, Pub/Sub, Flink, Spark Structured Streaming |

The clouds line up the same way on all three: AWS has Kinesis Data Streams and Firehose, Azure has Event Hubs, GCP has Pub/Sub — and Kafka runs on all of them. Day 12 (Kinesis) and Day 24 (Kafka and Flink) go deeper; for now the point is the decision rule. If the business can wait an hour, batch. If it cannot, streaming — and budget for the state, ordering, and replay problems that come with it.

## CDC: when the source changes, not just grows

The taxi sample is append-only: trips happen, rows get added, nothing is ever edited or deleted. Real source systems are not like that. Orders get cancelled, addresses get corrected, rows get deleted. Re-reading the whole source table every day to find those changes is the batch answer, and it works until the table is too big to re-read. Change data capture is the alternative: read the source's own log of changes instead of the table.

A database writes every insert, update, and delete to a write-ahead log before it touches the table. CDC tools — Debezium on Postgres and MySQL, AWS DMS, Fivetran, Airbyte — tail that log and emit each change as an event: this row was inserted, that row was updated to these values, this row was deleted. The pipeline then applies those events to the lake in order, instead of guessing what changed by comparing snapshots.

Two consequences worth knowing before you need them. First, a delete in the source has to become something in the lake: usually a tombstone — a marker row that says "this key is gone" — because object storage has no `DELETE FROM` (Day 5: you write whole new files, you do not edit old ones). Table formats like Delta, Iceberg, and Hudi exist largely to make that application of updates and deletes manageable; Day 25 covers them. Second, CDC only works if the source keeps its log long enough for the pipeline to read it. If the pipeline is down for a week and the log has rotated, the only recovery is a full re-read — which is why CDC pipelines always keep a full-refresh path as a fallback, even when they almost never use it.

For the taxi exercise today, CDC is simple: the "changes" are new rows arriving in a file, and the load has to apply exactly the new ones.

## Idempotency: the same input must be safe to load twice

Here is the failure that teaches the whole lesson. A batch job reads 5 new rows, writes 2 of them to the lake, and crashes before it records that it finished. The scheduler retries the job. It reads the same 5 rows and writes them again. The lake now has 4 new rows, two of them duplicates, and the total fare is wrong by $25.50. Nothing in the data says anything is wrong — the rows look perfectly ordinary. That is the worst kind of pipeline bug: silent, and only visible in a total that no longer matches the source.

The fix is idempotency: make loading the same input twice produce the same result as loading it once. There are two mechanisms, and the exercise uses both.

**A watermark.** A single stored value — the latest event time already loaded — that marks the boundary between "done" and "not yet". Each run only considers rows newer than the watermark, and it only advances the watermark after the write succeeds. If the job crashes mid-write, the watermark never moved, so the retry re-reads the same rows — and the second mechanism stops them from duplicating.

**A business key, deduped on write.** Every row has a natural identity — for a trip, `vendor_id` + `pickup` + `dropoff` + `fare`. Before loading, the job checks that key against everything already in the lake (and against the rows it has already quarantined). A row whose key is already there is skipped, however many times it arrives. The key is what makes a retry safe; the watermark is what makes a retry cheap, by skipping most of the file before the key check even runs.

![A timeline showing the watermark at Nov 2, 18:45 — rows before it are already loaded, new rows after it load, and one late Nov 1 row is held aside in quarantine](/static/images/30-day/day-06-watermark.png)

One honest caveat: a watermark assumes the source delivers roughly in order. A row that arrives *after* the watermark has passed its event time — a trip from Nov 1 that only reaches the pipeline on Nov 3 — is late data, and the watermark filter would silently drop it. Silently dropping data is the one thing a pipeline must never do, so late rows go somewhere visible instead: a quarantine file, counted and reported every run, for a human to decide about. In the exercise, exactly one row is late, and it is the row that proves the point.

## Retries: assume the network will fail, and make it boring

Every call a pipeline makes — to a bucket, a database, an API — will fail sometimes. The difference between a pipeline that survives and one that pages someone at 3am is rarely the happy path; it is the retry policy. Three rules cover most of it:

- **Retry with backoff, and cap it.** Wait a little longer after each failure (a second, then two, then four), and stop after a handful of attempts. Retrying instantly in a tight loop turns one outage into a self-inflicted denial of service.
- **Only retry what is safe to retry.** A read is always safe. A write is safe only if it is idempotent — which is the previous section, again. A non-idempotent write retried blindly is how duplicates happen.
- **Advance the watermark last.** The order inside one run matters: write the new files, verify the write, *then* move the watermark. If the order is reversed — watermark first, write second — a crash in between loses data permanently, and no retry can bring it back, because the retry thinks those rows are already done. Watermark-last is the single most important line in the exercise script.

## Day 6 exercise: an incremental load with a watermark (30 minutes)

Start from Day 5's lake: 6 rows, $101.00, watermark at 2026-11-02 18:45:00 — the latest pickup among the *loaded* rows (the 19:20 row was the bad −$5.00 fare, so it was never loaded and never moved the watermark). A new batch arrives, `trips_new.csv` — 5 rows, and every one of them is a trap:

```csv
vendor_id,pickup,dropoff,pu_zone,do_zone,passengers,distance_mi,fare
1,2026-11-03 09:00:00,2026-11-03 09:25:00,132,236,2,4.1,16.00
2,2026-11-03 14:10:00,2026-11-03 14:40:00,170,132,1,5.5,9.50
1,2026-11-03 09:00:00,2026-11-03 09:25:00,132,236,2,4.1,16.00
1,2026-11-01 11:00:00,2026-11-01 11:30:00,132,170,2,3.8,11.00
2,2026-11-03 18:00:00,2026-11-03 18:20:00,132,236,1,2.2,-3.00
```

Two genuinely new trips, the first one sent twice, one late trip from Nov 1, and one with a negative fare. Save `incremental_load.py`:

```python
"""Day 6 exercise: incremental load with a watermark.
Usage: python incremental_load.py
Needs: pip install polars duckdb
Assumes: lake/ from Day 5 (6 clean rows) + watermark.txt in this folder.
Safe to re-run: a second run loads 0 rows.
"""
import os

import duckdb
import polars as pl

KEY_COLUMNS = ["vendor_id", "pickup", "dropoff", "fare"]
W = os.path.dirname(os.path.abspath(__file__))
os.chdir(W)


def keys_of(df: pl.DataFrame) -> set:
    if df.height == 0:
        return set()
    return set(df.select(KEY_COLUMNS).iter_rows())


def main() -> None:
    watermark = open("watermark.txt").read().strip()
    print(f"Watermark before load: {watermark}")

    batch = pl.read_csv("trips_new.csv", try_parse_dates=True)
    print(f"Rows in new batch: {batch.height}")

    lake = pl.read_parquet("lake/**/*.parquet", hive_partitioning=True)
    seen = keys_of(lake)
    for name in ("late.csv", "dead_letter.csv"):
        if os.path.exists(name):
            seen |= keys_of(pl.read_csv(name, try_parse_dates=True))

    late_rows, dead_rows, to_load = [], [], []
    for row in batch.iter_rows(named=True):
        key = tuple(row[c] for c in KEY_COLUMNS)
        if key in seen:
            print(f"  skip (already seen): {key}")
            continue
        seen.add(key)
        if str(row["pickup"]) <= watermark:
            late_rows.append(row)
        elif not (row["fare"] > 0 and row["distance_mi"] > 0 and row["dropoff"] > row["pickup"]):
            dead_rows.append(row)
        else:
            to_load.append(row)

    new = pl.DataFrame(to_load, schema=batch.schema) if to_load else batch.clear()
    if new.height:
        new = new.with_columns(pl.col("pickup").dt.date().alias("pickup_date"))
        new.write_parquet("lake", partition_by=["pickup_date", "pu_zone"])
        open("watermark.txt", "w").write(str(new["pickup"].max()))
    if late_rows:
        pl.DataFrame(late_rows, schema=batch.schema).write_csv("late.csv")
    if dead_rows:
        pl.DataFrame(dead_rows, schema=batch.schema).write_csv("dead_letter.csv")

    print(f"Loaded: {new.height} | late (quarantined): {len(late_rows)} "
          f"| invalid (dead-lettered): {len(dead_rows)}")
    print(f"Watermark after load: {open('watermark.txt').read().strip()}")

    con = duckdb.connect()
    rows, total = con.execute(
        "SELECT count(*), sum(fare) FROM read_parquet('lake/**/*.parquet', hive_partitioning=true)"
    ).fetchone()
    print(f"Lake now: {rows} rows, total fare ${total:.2f}  (was 6 rows, $101.00)")


if __name__ == "__main__":
    main()
```

Run it — then run it again, with the same batch file, to prove the retry is safe:

```
$ python incremental_load.py
Watermark before load: 2026-11-02 18:45:00
Rows in new batch: 5
  skip (already seen): (1, datetime.datetime(2026, 11, 3, 9, 0), datetime.datetime(2026, 11, 3, 9, 25), 16.0)
Loaded: 2 | late (quarantined): 1 | invalid (dead-lettered): 1
Watermark after load: 2026-11-03 14:10:00
Lake now: 8 rows, total fare $126.50  (was 6 rows, $101.00)

$ python incremental_load.py
Watermark before load: 2026-11-03 14:10:00
Rows in new batch: 5
  skip (already seen): (1, datetime.datetime(2026, 11, 3, 9, 0), ...)
  skip (already seen): (2, datetime.datetime(2026, 11, 3, 14, 10), ...)
  skip (already seen): (1, datetime.datetime(2026, 11, 3, 9, 0), ...)
  skip (already seen): (1, datetime.datetime(2026, 11, 1, 11, 0), ...)
  skip (already seen): (2, datetime.datetime(2026, 11, 3, 18, 0), ...)
Loaded: 0 | late (quarantined): 0 | invalid (dead-lettered): 0
Watermark after load: 2026-11-03 14:10:00
Lake now: 8 rows, total fare $126.50  (was 6 rows, $101.00)
```

That output is real — this exact script was run twice to produce it. Three checks to do yourself before moving on:

1. **The total is exactly right.** $101.00 + $16.00 + $9.50 = $126.50, over 8 rows. The duplicate $16.00 trip counted once, the late $11.00 trip counted zero times (it is in `late.csv`, not the lake), and the −$3.00 trip counted zero times (it is in `dead_letter.csv`). If any of those three had leaked into the lake, the total would say so.
2. **The retry changed nothing.** The second run loaded 0 rows and the total stayed $126.50. That is the whole test for idempotency: run it twice, diff the lake, expect no diff. Put that test in every pipeline you ever write — Day 4's testing habit, applied to ingestion.
3. **The lake grew by partition, not by rewrite.** Two new partition folders appeared — `pickup_date=2026-11-03/pu_zone=132/` and `.../pu_zone=170/` — and the four Nov 1–2 folders were never touched. An incremental load that rewrites the whole lake on every run is a full load wearing a watermark's clothes.

![The incremental load in four steps — read the watermark, filter the batch, dedupe on the business key, then write new partitions and advance the watermark last](/static/images/30-day/day-06-incremental-load.png)

Stretch goal: decide what to do with the late row. The $11.00 Nov 1 trip is real money that belongs in the lake — it just arrived after the watermark passed it. Two honest options: reload the Nov 1 partition with the late row merged in (a targeted backfill — cheap here, expensive at scale), or accept a lateness window and set the watermark a little behind the newest data, so slightly-late rows still load (Flink calls this "allowed lateness"). Either is defensible; silently dropping it is not. Try the backfill: append the late row to the lake and check the total becomes $137.50 — then think about what that would cost if Nov 1 held a billion rows instead of three.

Tomorrow, Day 7: Week 1 Project — build the mini lakehouse. Bronze, silver, and gold in DuckDB from the Day 1 dataset, wired together with everything from Days 2 to 6: cleaned once, modelled once, landed as partitions, and kept fresh with a watermark.
