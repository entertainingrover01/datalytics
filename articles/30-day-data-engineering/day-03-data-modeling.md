---
title: Data Modeling: Star Schemas, Data Vault, and Medallion Architecture (Day 3 of 30)
author: Krishna Prasad Chapagain
date: 2026-11-22
summary: Day 3 of the 30-day plan is about the shape of your tables: star schemas for analytics, Data Vault for change and audit, medallion layers for the journey in between.
slug: day-03-data-modeling
tags: ["Data Engineering", "Data Modeling", "DuckDB", "Learning"]
---

# Data Modeling: Star Schemas, Data Vault, and Medallion Architecture (Day 3 of 30)

*This is Day 3 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Yesterday we cleaned the taxi data; today we decide what shape it should live in — because the shape of your tables decides the quality of every answer built on them.*

![A central node connected to satellite nodes in teal, amber, and blue — an abstract star schema](/static/images/30-day/day-03-hero.jpg)

## Why the shape of the table is the decision

Day 2 ended with a clean `trips` table: 6 good rows. It works as a single table — until someone asks a question it was not designed to answer. Which borough earns the most per trip? How did fares change after a vendor rebranded? What happens when the green-taxi feed arrives next month? Data modeling is answering those questions *before* they are asked, by choosing a shape for the data. Three shapes dominate real data engineering:

- **Star schema** — optimised for asking questions fast. One fact table, surrounded by dimensions.
- **Data Vault** — optimised for change and audit. New sources arrive without rebuilding anything.
- **Medallion architecture** — optimised for the journey from raw to trusted. Layers, not tables.

They are not rivals: a mature platform runs all three at once. Today: know which one solves which problem, and build the first one yourself.

## The star schema: facts in the middle, context around the edges

The star schema, from Ralph Kimball's dimensional modeling, splits data into two kinds of tables. **Fact tables** hold measurements — the numbers you sum, average, and count. **Dimension tables** hold context — the who, what, where, and when you slice those numbers by. Every query is one fact table joined to the dimensions it needs, each join a single hop.

![Star schema for NYC taxi trips: fact_trips in the centre with trip_key, foreign keys, and measures, surrounded by dim_vendor, dim_date, and dim_zone](/static/images/30-day/day-03-star-schema.png)

Three decisions define the design:

**1. The grain.** The grain is what one row in the fact table means — the most important sentence in any model, and the one most often left unwritten. Here it is *one row per trip*: every measure in `fact_trips` is true at trip level. A per-day summary would be a *different* fact table at day grain — never a second meaning smuggled into this one. When a fact table's numbers stop adding up, the grain was mixed.

**2. Surrogate keys.** The dimension keys are `vendor_key`, `zone_key`, `date_key` — small integers we made up, not the source system's `vendor_id` or zone number. Source keys change: vendors merge, zones get renumbered, IDs get reissued. The natural key stays in the dimension as an attribute, so the fact table never changes when the source does. The join key is ours; the source key is just data.

**3. Role-playing dimensions.** `dim_zone` is joined *twice* — once as the pickup zone, once as the dropoff zone. Same table, two foreign keys, no second copy of the zone data. This is a role-playing dimension: the standard answer whenever one dimension describes two parts of the same event.

One more concept, briefly: **slowly changing dimensions**. A zone gets renamed, a vendor rebrands — what happens to the old value? Type 1 overwrites it (history lost, queries simple); Type 2 keeps both rows, with `valid_from` / `valid_to` dates marking which version was current (history kept, joins need a date filter). Type 1 suits a zone rename; anything an auditor might ask about wants Type 2 — the stretch goal at the end of this article has you build one.

## Data Vault: model for change and audit

The star schema is built for questions. Data Vault is built for *arrivals* — new sources, new columns, new rules — and for proving, years later, exactly what the data said and when.

It has three table types:

- **Hubs** hold business keys and nothing else: one row per vendor ID, one per zone ID.
- **Links** hold relationships between hubs. `LINK_TRIP` records that this vendor, these two zones, and this trip belong together — keys only.
- **Satellites** hold the descriptive attributes, with a load date and record source on every row. `SAT_ZONE` carries borough and zone name; `SAT_TRIP` carries passengers, distance, fare, and times. When an attribute changes, a new row is added — the old one stays. History is the default, not an afterthought.

![Data Vault model for the taxi data: hubs for vendor, zone, and trip; a link table for trips; satellites carrying names, fares, and history](/static/images/30-day/day-03-data-vault.png)

The payoff: a new source never reshapes the existing tables — a new taxi feed means a new hub row and a new satellite row, and every satellite row's load date and source let an auditor reconstruct what the warehouse believed on any day. The cost is real, though: three times as many tables, hash keys everywhere, and queries that join hub → link → satellite before answering anything. Nobody queries a Data Vault directly — star schemas sit on top of it for analysts. It is the vault, not the shop window: it earns its keep for a regulated business with many changing sources, and it is overkill for a two-table taxi dataset — which is exactly why it is worth learning on a small example, where the structure is visible.

## Medallion: layers, not a model

Medallion architecture is a different kind of thing: not a table design but a *layering* discipline. Data flows through three layers:

- **Bronze** — raw, as it arrived: no cleaning, append-only. The copy you rebuild from when a pipeline corrupts something downstream.
- **Silver** — cleaned, deduplicated, typed. Day 2's cleaning CTE *is* a silver layer in miniature: 6 rows surviving.
- **Gold** — analytics-ready, modeled for questions. The star schema you build in today's exercise is a gold table.

That is the sketch Day 1 asked you to make, and what Day 7 builds for real. The key insight: medallion and star schemas are not alternatives — the star schema *lives in* gold. Medallion answers "how clean is this data, and how far has it travelled"; the star schema answers "how is it shaped for questions".

## Which one, when?

| | Star schema | Data Vault | Medallion |
|---|---|---|---|
| Solves | Fast, simple analytics queries | Change, audit, many sources | Raw → trusted progression |
| Tables | Few, wide, denormalised | Many, narrow, normalised | One copy per layer |
| History | Type 2 SCD, if you build it | Built in (satellites) | Bronze keeps the raw copy |
| Query cost | Low — one-hop joins | High — hub → link → satellite | Not a query model |

Rule of thumb: start with medallion layers and a star schema in gold. Add Data Vault when sources or audit requirements make the star schema's load logic painful to change — not because it sounds enterprise-grade.

## The same model, three clouds

The modeling ideas transfer; the engines have opinions:

- **BigQuery** charges by bytes scanned and handles wide denormalised tables well, so it favours flattening dimensions *into* the fact table for the hottest queries — still a star, just pre-joined.
- **Redshift** cares about *distribution* and *sort* keys: put the fact table's most-joined key (here, `date_key` or `pickup_zone_key`) as the distribution key so joins stay on one node, and sort by date so range filters skip whole blocks. The wrong distribution key means every query shuffles across the cluster.
- **Azure Synapse and Fabric** sit between the two: hash-distributed tables behave like Redshift, while Fabric's lakehouse lets the star schema live as Delta tables over the medallion layers.

## Day 3 exercise: model the taxi data as a star schema (45 minutes)

You need Day 2's `trips` table — recreate it from that article if your session is fresh. Four steps:

**Step 1 — Materialise the silver table.** Day 2's cleaning CTE becomes a real table:

```sql
CREATE TABLE trips_clean AS
WITH cleaned AS (
  SELECT * FROM trips
  WHERE fare > 0 AND distance_mi > 0 AND dropoff > pickup
),
deduped AS (
  SELECT *, ROW_NUMBER() OVER (
    PARTITION BY vendor_id, pickup, dropoff, fare ORDER BY vendor_id
  ) AS rn FROM cleaned
)
SELECT vendor_id, pickup, dropoff, pu_zone, do_zone, passengers, distance_mi, fare
FROM deduped WHERE rn = 1;
-- 6 rows: the duplicate and the -$5.00 fare are gone
```

**Step 2 — Build the dimensions.** Surrogate keys we own, natural keys kept as attributes (zone names are from the TLC's official lookup):

```sql
CREATE TABLE dim_vendor (
  vendor_key INTEGER PRIMARY KEY,
  vendor_id INTEGER NOT NULL,
  vendor_name VARCHAR NOT NULL
);
INSERT INTO dim_vendor VALUES
  (1, 1, 'Creative Mobile Technologies'),
  (2, 2, 'VeriFone Inc.');

CREATE TABLE dim_zone (
  zone_key INTEGER PRIMARY KEY,
  zone_id INTEGER NOT NULL,
  borough VARCHAR NOT NULL,
  zone_name VARCHAR NOT NULL
);
INSERT INTO dim_zone VALUES
  (1, 132, 'Queens', 'JFK Airport'),
  (2, 170, 'Manhattan', 'Murray Hill'),
  (3, 236, 'Manhattan', 'Upper East Side North');

CREATE TABLE dim_date (
  date_key INTEGER PRIMARY KEY,
  full_date DATE NOT NULL,
  day_of_week VARCHAR NOT NULL,
  month INTEGER NOT NULL,
  year INTEGER NOT NULL,
  is_weekend BOOLEAN NOT NULL
);
INSERT INTO dim_date VALUES
  (20261101, '2026-11-01', 'Sunday', 11, 2026, true),
  (20261102, '2026-11-02', 'Monday', 11, 2026, false);
```

In production `dim_date` is generated from a date series, not hand-written; two rows are enough to learn the shape.

**Step 3 — Load the fact table.** One row per trip, keys resolved through the dimensions, plus one derived measure (`trip_minutes`) computed at load time:

```sql
CREATE TABLE fact_trips AS
SELECT
  ROW_NUMBER() OVER (ORDER BY t.pickup) AS trip_key,
  v.vendor_key,
  pz.zone_key AS pickup_zone_key,
  dz.zone_key AS dropoff_zone_key,
  d.date_key,
  t.pickup::TIME AS pickup_time,
  t.dropoff::TIME AS dropoff_time,
  t.passengers,
  t.distance_mi,
  t.fare,
  date_diff('minute', t.pickup, t.dropoff) AS trip_minutes
FROM trips_clean t
JOIN dim_vendor v ON v.vendor_id = t.vendor_id
JOIN dim_zone pz ON pz.zone_id = t.pu_zone
JOIN dim_zone dz ON dz.zone_id = t.do_zone
JOIN dim_date d ON d.full_date = t.pickup::DATE;
```

**Step 4 — Prove it and query it.** First, two checks: the fact table has 6 rows, and its fares still sum to the $101.00 in `trips_clean` — a load that changes the total is wrong. Then the questions the model exists to answer:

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
| JFK Airport | Queens | 4 | 66.00 | 16.50 |
| Murray Hill | Manhattan | 1 | 27.00 | 27.00 |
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
| 2026-11-01 | Sunday | 3 | 43.50 | 14.50 | 16.7 |
| 2026-11-02 | Monday | 3 | 57.50 | 19.17 | 26.7 |

Both queries are one fact table and one dimension — the single-hop join the star schema promises.

**Stretch goal:** add a `dim_time` (hour of day, rush-hour flag); or implement a Type 2 change — rename "Murray Hill" with `valid_from` / `valid_to` dates and a second version of the row. Keep the model: Day 7's lakehouse loads this star schema as its gold layer.

Tomorrow, Day 4: Python for Pipelines — pandas vs Polars, and testing the code that moves your data.
