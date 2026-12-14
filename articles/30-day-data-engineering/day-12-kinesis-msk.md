---
title: Kinesis + MSK — Streaming Ingestion, Shards, and Buffers (Day 12 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-14
summary: Day 12 streams the lake instead of batching it. Kinesis Data Streams shards decide ordering and throughput, Firehose buffers decide file sizes and the bill, and MSK buys the Kafka ecosystem at a fixed floor. The exercise streams the 9 trips as events with duplicates and a late arrival, dedupes them back to $137.50, and prices all three services on the same 500-records-per-second scenario.
slug: day-12-kinesis-msk
tags: ["Data Engineering", "AWS Kinesis", "Amazon MSK", "Streaming", "Learning"]
---

# Kinesis + MSK — Streaming Ingestion, Shards, and Buffers (Day 12 of 30)

*This is Day 12 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Day 6 covered ingestion patterns in the abstract: batch, micro-batch, streaming. Days 7–11 built the batch side of that story — a lake, Glue, Athena, Redshift, EMR. Today the data stops arriving in files and starts arriving as a stream, and three AWS services divide the work: Kinesis Data Streams is the pipe, Amazon Data Firehose is the delivery truck to S3, and Amazon MSK is Kafka with the operations removed. The streaming lesson in one sentence: ordering is per-key, delivery is at-least-once, and the buffer is where correctness and cost are both decided.*

![Trip events flow from a producer into two stream shards, through a buffer that flushes on size or time, and land as date-partitioned files in the lake](/static/images/30-day/day-12-hero.png)

## The streaming mental model: a log you read, not a queue you empty

Batch ingestion hands you a file and asks "process this." Streaming hands you an endless sequence of records and asks "keep up." The abstraction underneath Kinesis and Kafka is the same: an append-only **log**, split into parallel lanes — **shards** in Kinesis, **partitions** in Kafka. Producers append records; consumers read them in order within a lane, remember their position (a **checkpoint** in Kinesis, an **offset** in Kafka), and can re-read from an earlier position because records stay in the log for a **retention** window (24 hours by default in Kinesis, extendable to 365 days; Kafka retention is yours to configure).

Three consequences shape every streaming design:

1. **Ordering is per-key, never global.** Records with the same partition key land in the same lane and keep their order there. Records with different keys may be read in any relative order. If "trip t9 must be processed after trip t3" matters, they need the same key — and that key becomes a throughput limit, which is Day 11's skew problem wearing a streaming uniform.
2. **Delivery is at-least-once.** Consumers checkpoint after processing; a crash between processing and checkpointing replays records. Duplicates are not a bug to prevent but a fact to absorb — dedupe by a stable event id, or make the sink idempotent so writing the same record twice changes nothing.
3. **Event time is not arrival time.** A record's event time is when the trip happened; its arrival time is when the producer sent it. Mobile producers retry, tunnels happen, clocks skew. A **watermark** — "we believe all events older than T have arrived" — is how streaming systems decide when a window is complete, and anything arriving after its watermark is **late data** that needs an explicit policy: drop it, side-output it, or merge it in a backfill.

## Kinesis Data Streams: shards are the unit of everything

Kinesis Data Streams (KDS) is the AWS-native log. A stream is a set of shards; each shard accepts up to 1 MB/s or 1,000 records/s of writes and serves 2 MB/s of reads. The producer supplies a **partition key** per record; Kinesis hashes the key to choose the shard, so key choice is shard-balance choice. Use a high-cardinality key (trip id, device id) for even spread; use a low-cardinality key (zone, city) only when per-key ordering for that key is a real requirement — and accept that a hot key throttles at one shard's limit no matter how many shards the stream has.

Capacity comes in two modes. **Provisioned**: you choose the shard count and pay per shard-hour ($0.015/shard-hour in us-east-1) plus PUT payload units ($0.014 per million 25 KB units). **On-demand Standard**: Kinesis scales shards for you, billed per stream-hour ($0.04) plus data in ($0.08/GB) and out ($0.04/GB). On-demand is the right default for spiky or unknown traffic; provisioned wins when throughput is steady enough to size — the exercise prices both on the same workload. Consumers read with `GetRecords` polling or **enhanced fan-out**, which gives each consumer its own 2 MB/s per shard instead of sharing the shard's read budget — the difference between one consumer and five consumers all reading at full speed.

KDS is a pipe, not a destination. Records sit in the stream for the retention window and then are gone; something must consume them into durable storage. That something is usually Firehose, a Lambda, or a Spark/Flink streaming job (Day 11's engine, running continuously).

## Firehose: the buffer is the product

Amazon Data Firehose reads from KDS (or accepts direct PUTs) and delivers to S3, Redshift, OpenSearch, and other sinks — no consumer code to write. Its one real decision is the **buffer**: Firehose accumulates records and flushes when either a size threshold (1–128 MB, default 5 MB) or a time threshold (0–900 s, default 300 s) is hit, whichever comes first. That single setting trades latency against file size: a 60-second buffer lands data in a minute but writes small files that make Athena and Spark pay per-file overhead forever (Day 9's small-files lesson); a 5-minute buffer writes healthy files and makes "real-time" mean five minutes. **Dynamic partitioning** splits the buffer by record fields — `pickup_date`, say — so files land already partitioned for the lake, at the cost of one buffer per partition value: more partitions, smaller files. Firehose can also convert JSON to Parquet or ORC in flight ($0.018/GB on top of delivery), which is usually worth it — the lake should receive columnar files, not raw JSON.

Firehose pricing has one sharp edge: delivery is $0.029/GB for the first 500 TB/month, but **billed in 5 KB increments per record**. A 500-byte event bills as 5 KB — ten times its size. Small-record streams are where Firehose quietly stops being the cheap option, and the exercise shows the flip with real numbers.

## MSK: Kafka, with the pager handed back

Amazon MSK is managed Apache Kafka: brokers, partitions, consumer groups, offsets, schema registry, and the entire Kafka ecosystem (Kafka Connect, ksqlDB, Flink connectors, every library that speaks the Kafka protocol). You pick it when portability or ecosystem matters — existing Kafka producers/consumers, Connect sinks, multi-cloud plans — or when retention and replay semantics need Kafka's exact controls. Provisioned MSK bills per broker-hour (kafka.m7g.large at $0.204/hour) plus storage ($0.10/GB-month), so there is a fixed floor whether you send ten records or ten million; MSK Serverless removes the floor ($0.75/cluster-hour plus per-partition and per-GB charges) at a higher marginal rate.

KDS versus MSK is rarely a features contest. It is: native-AWS simplicity and per-GB pricing with no floor (KDS on-demand), versus Kafka compatibility and ecosystem at a provisioned floor (MSK). Teams that "might move clouds someday" should be honest about how often that day comes; teams already running Kafka anywhere should not rewrite producers to save broker-hours.

| | Kinesis Data Streams | Firehose | MSK (provisioned) |
|---|---|---|---|
| Role | The log / pipe | Delivery to sinks | Kafka log + ecosystem |
| Lane | Shard (1 MB/s write) | — (buffers per partition) | Partition |
| Ordering | Per partition key | Preserves stream order per file | Per partition key |
| Retention | 24 h – 365 days | None (delivers, then forgets) | Configurable |
| Consumer code | Yes (or Lambda/Flink) | No | Yes (Kafka clients) |
| Pricing shape | Per shard-hour or per GB | Per GB, 5 KB record increments | Per broker-hour + storage floor |
| Pick it when | AWS-native streaming, spiky load | Landing streams in S3/Redshift | Kafka ecosystem or portability |

## The exercise: stream the 9 trips, lose none of them

`stream_local.py` streams the same 9 trips ($137.50) as events — with two redeliveries (at-least-once) and one late event (event time 650 s, arriving at 1,500 s) — through a 2-shard stream keyed by zone, a Firehose-style buffer (flush at 3 records or 250 s, partitioned by pickup date), and a dedupe-plus-watermark sink. It is a mechanics simulation: shard assignments, flush counts, object counts, and billed GB are exact for this dataset and scenario; wall-clock latency is not claimed.

```
Stream: 9 trip events ($137.50) + 2 redeliveries = 11 records delivered (at-least-once)

Kinesis Data Streams (2 shards, partition key = pu_zone):
  shard 0: ['t1', 't2', 't4', 't5', 't7', 't7', 't9']
  shard 1: ['t3', 't6', 't3', 't8']
  ordering is guaranteed per shard (per key), never across shards

Firehose (flush at 3 records or 250s, partition by pickup_date):
  flush 1 (size): 3 records -> 1 S3 objects {'2026-11-01': ['t1', 't2', 't3']}
  flush 2 (size): 3 records -> 2 S3 objects {'2026-11-01': ['t4'], '2026-11-02': ['t5', 't6']}
  flush 3 (size): 3 records -> 3 S3 objects {'2026-11-01': ['t3'], '2026-11-02': ['t7'], '2026-11-03': ['t8']}
  flush 4 (time): 2 records -> 2 S3 objects {'2026-11-02': ['t7'], '2026-11-03': ['t9']}
  total: 4 flushes, 8 objects (one buffer per partition)

Dedupe by event_id + watermark (allowed lateness 100s):
  accepted on time: 8 events, $121.50
  late file: ['t9'] ($16.00) -> backfill merge
  duplicates dropped: 2
  reconciled after backfill: $137.50

Cost scenario: 500 rec/s x 500 B x 30 days = 648 GB, one consumer (us-east-1 list)
  KDS provisioned (1 shard): $28.94  (shard-hours + PUT units)
  KDS on-demand Standard:    $106.56  (stream-hours + GB in/out)
  Firehose direct PUT:       $192.43  (billed 6,636 GB after 5 KB rounding)
  MSK provisioned (3 brokers): $450.64  (broker-hours + 100 GB storage)
  small records flip Firehose: 500 B billed as 5 KB is 10x the bytes
```

Read the output the way a streaming design review would:

- **Zone 132 is the hot key again.** Shard 0 carries 7 of 11 records because zone 132 dominates the trips — Day 11's skew, now as a shard-throughput ceiling. Keying by trip id would balance the shards and lose per-zone ordering; the design question is whether anything downstream actually needs zone-ordered trips. Usually the answer is no, and the fix is a better key, not more shards.
- **Dynamic partitioning multiplies objects.** Eleven records became 8 S3 objects because each date partition buffers separately. At production scale this is the small-files factory: partition by date only, keep buffers at minutes not seconds, and compact downstream (Day 9's `OPTIMIZE`-style maintenance, or a daily Glue/EMR compaction job).
- **Correctness came from the sink, not the stream.** The stream delivered 11 records for 9 trips and one of them late. Dedupe by `event_id` collapsed the redeliveries; the watermark routed t9 to a late file instead of silently dropping or double-counting it; the backfill merge reconciled to $137.50. Every streaming pipeline needs these three mechanisms named explicitly — "the stream handles it" is how revenue goes missing.
- **The cheapest pipe depends on record size.** At 500 B records, provisioned KDS ($28.94) beats on-demand ($106.56) because the load is steady and one shard suffices; Firehose direct PUT ($192.43) pays the 5 KB rounding on every record; MSK's floor ($450.64) buys Kafka, not throughput. Change the record size to 10 KB and Firehose's rounding vanishes while KDS PUT units double — rerun the script with your own numbers before quoting any of these.

![Producer events keyed by zone enter two Kinesis shards (or MSK partitions), pass through a Firehose buffer that flushes on size or time into date-partitioned S3 objects, and land in a sink that dedupes by event id and routes late events to a backfill](/static/images/30-day/day-12-stream-flow.png)

## Checks before you call a stream production-ready

- **Name the key and defend it.** Write down the partition key, the ordering it guarantees, and the hottest key's share of traffic. If one key exceeds a shard, redesign the key before adding shards.
- **Prove effectively-once.** Inject duplicates and a late event in a test, like the exercise does, and reconcile the sink to a known total. If you cannot state the dedupe key and the late-data policy in one sentence each, the pipeline is not done.
- **Watch iterator age, not just throughput.** Consumer lag (Kinesis `GetRecords.IteratorAgeMilliseconds`, Kafka consumer-group lag) is the metric that says the stream is falling behind; throughput graphs alone will look healthy while data ages.
- **Budget the buffer.** Choose Firehose size/time thresholds from the latency requirement backwards, then check the resulting file sizes against what Athena/Spark want (128 MB+). Partition by the fewest fields that serve the queries.
- **Price at your record size.** KDS PUT units (25 KB), Firehose increments (5 KB), and MSK's floor all punish different shapes. The cost model is a five-line script; run it with real record sizes and rates.

Tomorrow, Day 13: orchestration — Step Functions and MWAA, the services that decide what runs when, retry what failed, and turn these individual jobs into a pipeline that runs itself.
