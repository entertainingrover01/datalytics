---
title: Step Functions + MWAA — Orchestration, Retries, and Idempotent Reruns (Day 13 of 30)
author: Krishna Prasad Chapagain
date: 2026-12-14
summary: Day 13 turns the Week 2 jobs into a pipeline that runs itself. Step Functions models the pipeline as a state machine — Task, Choice, Map, Retry, Catch — priced per state transition with no idle cost, while MWAA runs Apache Airflow DAGs on an always-on environment floor. The exercise runs the Day 7 lakehouse as a 13-transition state machine, survives a transient failure on retry, reruns without double-counting the $137.50, and fails safely on empty input.
slug: day-13-step-functions-mwaa
tags: ["Data Engineering", "AWS Step Functions", "Amazon MWAA", "Apache Airflow", "Orchestration", "Learning"]
---

# Step Functions + MWAA — Orchestration, Retries, and Idempotent Reruns (Day 13 of 30)

*This is Day 13 of a 30-day plan to learn data engineering across AWS, Azure, and GCP — one article a day, each ending with something to build. Days 8–12 built the moving parts: Glue jobs, Athena queries, Redshift loads, Spark transforms, Kinesis streams. None of them answers the operational questions: what runs first, what happens when step three fails at 2 a.m., and is it safe to just run the whole thing again? Orchestration is the layer that answers those questions in code instead of in a runbook. On AWS the choice is between Step Functions, a serverless state machine, and MWAA, managed Apache Airflow. The orchestration lesson in one sentence: a pipeline is a graph of states with explicit failure paths, and a rerun must be boring.*

![A state machine of connected nodes: ingest, validate, a choice, three parallel map branches, load, and a failure path looping back on retry](/static/images/30-day/day-13-hero.png)

## The orchestration mental model: states, transitions, and failure as a path

A cron job knows one thing: start this at 06:00. An orchestrator knows the shape of the whole pipeline: these steps, in this order, with these dependencies, these retries, and this behavior when each step fails. That shape is the product. Everything else — scheduling, logging, alerting — hangs off it.

Step Functions expresses the shape in Amazon States Language (ASL), a JSON dialect with a small vocabulary worth memorizing:

- **Task** — do work: invoke a Lambda, start a Glue job (`.sync` waits for completion), run an Athena query, call any AWS API.
- **Choice** — branch on the data: rows present? file arrived? quality gate passed?
- **Map** — fan out: run the same steps once per item (per date partition, per file, per table), in parallel, with a concurrency cap.
- **Parallel** — fan out into different branches and join.
- **Wait** — pause without paying for compute.
- **Retry** — on a named error, try again with backoff: interval, multiplier, max attempts, optional jitter.
- **Catch** — on a named error after retries, go somewhere deliberate: quarantine, notify, fail cleanly.

Airflow expresses the same shape as a Python DAG: tasks with operators, `>>` dependencies, sensors that wait for files or partitions, and a scheduler that knows about data intervals — the logical date a run is *for*, which is what makes backfills ("rerun March 1–7 with the fixed code") a first-class operation instead of a shell script. That data-interval awareness is Airflow's deepest idea, and the main reason data teams standardized on it.

Three consequences shape every orchestration design:

1. **Failure is a path in the diagram, not a surprise.** Every Task either succeeds, retries, or catches. If the diagram has no arrow for "the source file never arrived," the pipeline's answer to that event is undefined behavior — usually a human at 2 a.m.
2. **Retries only help if steps are idempotent.** Retrying a step that appends rows double-counts revenue. Retrying a step that overwrites a partition is free. Orchestration and idempotency are one design decision, not two (Day 6's lesson, now with teeth).
3. **The execution history is the audit trail.** A good orchestrator can answer "what ran, with what input, how many attempts, and where did it stop" months later. That record is what turns a pipeline from a script someone runs into a system a team trusts.

## Step Functions: the state machine is the pipeline

Step Functions comes in two workflow types. **Standard** workflows run up to a year, execute each step exactly once (retries aside), and keep a full, durable execution history — built for long-running, auditable, human-in-the-loop processes. **Express** workflows run up to five minutes at very high volume, priced per request plus duration — built for event processing where the history of any single execution matters less than throughput.

Pricing is the headline: Standard bills **$0.025 per 1,000 state transitions** in us-east-1, with 4,000 transitions free every month, and every state entered counts — including Choice states, Map branch states, and retries. There is no charge while a workflow waits, and no idle floor: a pipeline that runs once a day costs effectively nothing (the exercise prices this exactly). The cost trap is volume multiplied by chattiness: a workflow with 50 states invoked a million times a month is 50 million transitions. The fix is architectural, not financial — do bulk work inside one Task (a Glue job, a Lambda loop) instead of modelling every row as a state.

Step Functions' other strength is native service integration: starting a Glue job and waiting for it, running an Athena query, sending an SQS message, waiting for a human approval via a task token — all without glue Lambda functions. For an AWS-native pipeline (Days 8–12 are exactly that), the state machine reads like the architecture diagram, because it is one.

Its honest limits: scheduling is external (EventBridge Scheduler starts executions; Step Functions itself is not a cron), data-interval/backfill semantics are yours to build (pass the logical date as execution input, and make every step partition-scoped), and complex Python logic does not belong in ASL — it belongs in the Tasks the machine invokes.

## MWAA: Airflow, with the pager partially handed back

Amazon MWAA runs Apache Airflow for you: scheduler, web server, and workers as a managed environment, DAGs in S3, logs in CloudWatch. What you are buying is the Airflow ecosystem — hundreds of operators and sensors, the Python DAG authoring model your team may already know, data-interval scheduling, backfills, and a UI built for data teams. MWAA Serverless removes the always-on environment and bills per task duration instead, which narrows the cost gap for spiky workloads.

The cost shape is the mirror image of Step Functions: a provisioned MWAA environment bills per hour whether anything runs or not — a small environment is roughly $0.49/hour, about $358/month before extra workers. That floor is trivial for a platform team running two hundred DAGs and absurd for one daily pipeline. MWAA also still leaves you operating Airflow itself: version upgrades, plugin compatibility, scheduler performance, and the occasional task stuck in a state only the metadata database understands.

Pick MWAA when the team already speaks Airflow, when backfill semantics and sensors dominate the design, or when portability across clouds matters. Pick Step Functions when the pipeline is AWS-native, event-driven, or small enough that an always-on scheduler costs more than the work it schedules.

| | Step Functions (Standard) | Step Functions (Express) | MWAA (Airflow) |
|---|---|---|---|
| Model | State machine (ASL JSON) | State machine, high volume | Python DAGs |
| Max duration | 1 year | 5 minutes | Unbounded (task-level) |
| Scheduling | External (EventBridge) | External / event-driven | Built-in, data intervals |
| Backfills | Build them (date as input) | Build them | First-class |
| Failure handling | Retry + Catch per state | Retry + Catch per state | Retries, sensors, callbacks |
| Execution history | Durable, per execution | CloudWatch Logs | Airflow UI + metadata DB |
| Pricing shape | $0.025 / 1,000 transitions, 4,000 free | Per request + duration | ~$0.49/hr floor + workers |
| Idle cost | $0 | $0 | The floor, always |
| Pick it when | AWS-native pipelines, audit trails | Event floods, short tasks | Airflow team, backfill-heavy |

## The exercise: run the lakehouse as a state machine

`orchestrate_local.py` runs the Day 7 mini-lakehouse — 13 bronze rows, 9 silver trips, gold revenue by date — as a state machine: Ingest, Validate, a Choice on data presence, a Map over the three date partitions (each branch's first attempt fails transiently and recovers on retry), Load with partition overwrite, Reconcile against the known $137.50, and Notify. A second execution proves the rerun is boring, and a third, fed an empty bronze partition, proves the Catch path fails safely instead of loading nothing and calling it success.

```
Pipeline: 13 bronze rows -> 9 silver trips -> gold revenue by date

Execution 1 (first run): SUCCEEDED after 13 state transitions
  IngestBronze: 13 raw rows landed
  ValidateBronze: 13 rows present
  ChoiceDataPresent: rows > 0 -> TransformSilver
    Map[2026-11-01]: attempt 1 failed (transient failure: downstream throttled); retry 1 of 3 after 2s backoff
    Map[2026-11-01]: attempt 2 -> 4 silver rows
    Map[2026-11-02]: attempt 1 failed (transient failure: downstream throttled); retry 1 of 3 after 2s backoff
    Map[2026-11-02]: attempt 2 -> 3 silver rows
    Map[2026-11-03]: attempt 1 failed (transient failure: downstream throttled); retry 1 of 3 after 2s backoff
    Map[2026-11-03]: attempt 2 -> 2 silver rows
  LoadGold: partitions overwritten {'2026-11-01': 54.5, '2026-11-02': 57.5, '2026-11-03': 25.5}
  ReconcileGold: gold total $137.50 == expected $137.50
  NotifyDone: success event published

Execution 2 (idempotent rerun): SUCCEEDED after 13 state transitions
  (identical history — same retries, same partitions)
Idempotency: gold after rerun still {'2026-11-01': 54.5, '2026-11-02': 57.5, '2026-11-03': 25.5} = $137.50 (overwrite, not append)

Execution 3 (empty bronze): FAILED safely after 4 state transitions
  IngestBronze: 0 raw rows landed
  ValidateBronze FAILED (bronze partition is empty) -> Catch -> QuarantinePartition
  FailExecution: nothing loaded, on-call notified

State transitions per successful run: 13 (retries add transitions; every state entered counts)
Cost scenario (us-east-1 list):
  Step Functions Standard, daily run:   390 transitions/mo -> $0.00 (inside the 4,000 free)
  Step Functions Standard, hourly run:  9,360 transitions/mo -> $0.13
  Step Functions Standard, 1,000/day:   390,000 transitions/mo -> $9.65
  MWAA small environment floor:         $0.49/hr x 730h = $357.70/mo before workers, running or idle
```

Read the output the way an operations review would:

- **The retry recovered the run without a human.** Each Map branch failed once, waited out its backoff, and succeeded on attempt two. Nobody was paged, and the execution history says exactly what happened. That is the entire value proposition of orchestration in one line of output — the alternative is a cron job that failed silently and a dashboard that is quietly stale.
- **The rerun changed nothing, which is the point.** Execution 2 overwrote the same three partitions and reconciled to the same $137.50. Because Load replaces partitions instead of appending, "just run it again" is a safe operational move — the sentence every on-call engineer wants to be able to say. An append-based load would have produced $275.00 and a very different morning.
- **Empty input failed loudly and loaded nothing.** Execution 3 is the Catch path doing its job: validation caught the empty partition, routed it to quarantine, and failed the execution with a notification. The dangerous version of this pipeline is the one that treats zero rows as success and publishes an empty gold table downstream.
- **Orchestration cost is a rounding error until it isn't.** At 13 transitions a run, even 1,000 runs a day costs $9.65 a month on Step Functions Standard; MWAA's floor is $357.70 before workers. The MWAA premium buys Airflow's ecosystem and backfill semantics, not transitions — pay it when those are worth more than $350 a month to the team, which for a platform team they often are.

![The Day 13 state machine: Ingest feeds Validate, a Choice branches to three parallel Map transforms with retries, Load overwrites gold partitions, Reconcile checks the $137.50 total, and a Catch path routes validation failures to Quarantine](/static/images/30-day/day-13-state-machine.png)

![Monthly orchestration cost compared: Step Functions daily $0.00, hourly $0.13, a thousand runs a day $9.65, against the MWAA small-environment floor of $357.70 before workers](/static/images/30-day/day-13-cost.png)

## Checks before you call a pipeline orchestrated

- **Draw the failure arrows.** For every step, name what happens on transient failure (retry policy), on bad data (catch and quarantine), and on missing input (sensor or choice, with a timeout). If an arrow is missing, production will draw it for you.
- **Prove the rerun.** Execute the pipeline twice against the same input and reconcile. Partition overwrite, merge-on-key, or delete-then-insert — pick one, and test it, before the first real backfill.
- **Pass the logical date explicitly.** Every run should know which date it is *for*, independent of when it executes. Airflow gives you data intervals; in Step Functions, put the date in the execution input and scope every read and write by it.
- **Count your transitions.** Map fan-out multiplies state counts — 13 transitions here became 390,000 a month at 1,000 runs a day. Keep per-row work inside Tasks, and price the machine before the volume arrives.
- **Alert on the execution, not the job.** A failed Glue job inside a recovered state machine is not an incident; a failed execution is. Wire notifications to execution failure and to reconciliation mismatches, and let retries absorb the noise in between.

Tomorrow, Day 14: the Week 2 project — one end-to-end AWS pipeline, S3 to Glue to Athena and Redshift, orchestrated by today's state machine and reconciled end to end.
