---
title: My First Merged Open-Source PR: Fixing time64[ns] Writes in PyIceberg
author: Krishna Prasad Chapagain
date: 2026-11-26
summary: My first merged open-source contribution: a small fix in Apache PyIceberg so PyArrow time64[ns] columns can be written to Iceberg, mirroring the timestamp downcast that already existed. The issue, the fix, the review, and what I learned.
slug: first-merged-open-source-pr-pyiceberg-time64
tags: ["Open Source", "PyIceberg", "Apache Iceberg", "PyArrow", "Python"]
---

# My First Merged Open-Source PR: Fixing time64[ns] Writes in PyIceberg

On November 26, my first open-source pull request was merged into Apache PyIceberg. It was a small fix — 63 lines added, 3 removed, across 3 files — and that is exactly the point of this post. Small, well-scoped fixes are how you get into a big project.

The PR is [apache/iceberg-python#4471](https://github.com/apache/iceberg-python/pull/4471). It closes issue #1169: writing a PyArrow table with a `time64[ns]` column to Iceberg failed outright.

![An iceberg floating on dark water under a large clock face, with fine time ticks running through the scene](/static/images/open-source/pyiceberg-time64-hero.jpg)

## The problem

PyArrow's `time64` type stores a time of day as a 64-bit integer, and it comes in two units: nanoseconds (`time64[ns]`) and microseconds (`time64[us]`). Iceberg's `time` type is microsecond precision by spec — there is no nanosecond time in Iceberg.

So when you tried to write a table with a `time64[ns]` column, PyIceberg raised:

```
Unsupported type: time64[ns]
```

The annoying part was that the analogous case already worked. Timestamps had the same problem — `timestamp[ns]` can't be stored in Iceberg either — and that had been solved since #848 with an opt-in downcast: set the `downcast-ns-timestamp-to-us-on-write` configuration property, and PyIceberg downcasts `timestamp[ns]` to `timestamp[us]` on write. `time` just never got the same treatment. If you had a nanosecond time-of-day column, you had to downcast it yourself before writing.

## Finding the issue

I picked #1169 deliberately. Two earlier attempts at it had closed unmerged, and no PR was active when I looked — I checked that before writing any code, because the fastest way to waste an evening on open source is to fix something someone else is already fixing. The issue was also the right size: bounded, a clear existing pattern to mirror, and a real gap rather than a cosmetic one.

The pattern to mirror was the timestamp downcast. The fix did not invent a new mechanism. It extended the one the maintainers had already approved, gated on the same configuration property, so a user who opts into timestamp downcasting gets time downcasting with the same flag.

## The fix

Two changes in `pyiceberg/io/pyarrow.py`:

**1. Schema mapping — `_ConvertToIceberg.primitive`.** A `time64[ns]` PyArrow type now maps to Iceberg's `TimeType()` (with a warning) when `downcast-ns-timestamp-to-us-on-write` is set. When the flag is not set, it raises a `TypeError` that points the user at that property, instead of the old generic unsupported-type error. `time64[us]` keeps working exactly as before.

**2. Data conversion — `ArrowProjectionVisitor._cast_if_needed`.** A new `TimeType` branch casts a `time64[ns]` array to `time64[us]` (`safe=False`) on write when the flag is set. This is the half that is easy to forget: mapping the schema is not enough, the data itself has to be downcast too, or the write would still fail on the values.

The behaviour for a user looks like this:

```python
import pyarrow as pa

table = pa.table({"event_time": pa.array([...], type=pa.time64("ns"))})

# before: Unsupported type: time64[ns]
# with "downcast-ns-timestamp-to-us-on-write": "true"
#    -> writes, values downcast to microseconds
```

Why is the downcast opt-in instead of automatic? Because downcasting loses precision — nanoseconds to microseconds divides by 1,000. Silently dropping precision on write would be a data correctness decision made on the user's behalf. The config gate is the project saying: this loses information, so you have to ask for it. That is the right call, and it is why the fix reuses the existing flag instead of adding a new one.

![The write path for a time64 column: a time64[ns] array reaches the downcast flag, and either casts to time64[us] and writes as Iceberg TimeType, or raises a TypeError pointing at the configuration property](/static/images/open-source/pyiceberg-time64-write-path.png)

## Tests

Half the PR is tests — three new ones and one updated:

- `test_pyarrow_time64_ns_to_iceberg_downcast` and `test_pyarrow_time64_ns_to_iceberg` (updated) cover the schema mapping with and without the flag.
- `test__to_requested_schema_time_ns_downcast` covers the actual data cast on write.
- `test__to_requested_schema_time_ns_without_downcast_raises_exception` covers the error path when the flag is off.

The two affected test files pass clean: 296 passed, 3 skipped. `ruff check` and `ruff format` are clean too.

![Time precision from nanoseconds to milliseconds, showing Iceberg's time type sitting at microseconds and the nanosecond-to-microsecond downcast dividing by 1,000](/static/images/open-source/pyiceberg-time64-precision.png)

## The review

Fokko, a PyIceberg maintainer, reviewed it the next day and approved with a one-liner: "Thanks for adding this @entertainingrover01 LGTM". It merged on November 26. No requested changes, no second round — which I take as confirmation that mirroring the existing pattern was the right approach. When your change looks like the code around it, reviewers have very little to argue with.

## What I learned

**Small is a feature, not a limitation.** A 63-line fix in a project the size of PyIceberg is a real contribution: it unblocks anyone writing nanosecond time columns, and it got reviewed and merged in four days. Big refactors get debated; small gap-fills get merged.

**Mirror the existing pattern.** The timestamp downcast was the template for everything — the flag, the warning, the error message, the test shapes. I did not design anything new. Extending a blessed pattern is faster to write and far easier to review than inventing one.

**Check the issue is actually open before you start.** Two earlier PRs on this issue closed unmerged. If either had still been active, my work would have been a duplicate. A few minutes checking issue and PR status is the cheapest part of the whole process.

**Precision loss should be opt-in.** The config gate is not boilerplate — it is the project refusing to silently lose data. Any fix that touches precision or rounding should carry that same thinking.

**Tests are half the PR.** The implementation is 19 lines in one file. The tests are 44 lines across two files. That ratio is normal for a project like this, and it is what lets a maintainer approve with confidence.

## What's next

The Narwhals fix I opened the same week — PyArrow `clip` with null per-row bounds — is still waiting on review. And a dbt-duckdb fix for incremental models with indexes under `sync_all_columns` went up as a PR the same week. The plan is the same for both: small, unclaimed, mirroring what the project already does.
