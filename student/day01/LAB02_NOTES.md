# Day 1 — Lab 02 evidence notes

**Author:** Ahmed Alqahtani · **Lab 02 · Compare cost and local scan evidence** · LO2, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 02 — Cost assumptions and local CSV vs Delta scan |
| Run date | 2026-12-01 |
| Repository | `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq` |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, `local[2]` · workspace `day01_bronze_f0mj5baf` |
| Dataset manifest SHA-256 | `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | Successful Lab 01 Bronze workspace (reused, not rebuilt) + `trips.csv` |

## What ran

`day01/STUDENT.ipynb` → "Lab 02: compare cost assumptions and storage reads":

1. `cost_report()` → `reports/cost_model_result.json` (part A).
2. `benchmark(spark, SOURCE, WORK, repetitions=4)` → `reports/benchmark.json`, `reports/plans/csv.txt`, `reports/plans/delta_v0.txt` (parts B–F), validated by `validate_stage_result("lab02_scan", …)`.

## Evidence and interpretation

### Part A — Cost (hypothetical teaching units, not currency)

- Always-on: 720 h × 4 cores × 0.50 = 1,440 compute + 20 storage = **1,460 TU**.
- Scheduled: (2 h work + 0.25 h startup) × 30 = 67.5 h → 135 compute + 20 storage + 30 orchestration = **185 TU**.
- Difference with sign: always-on − scheduled = **+1,275 TU** → scheduled is cheaper by ≈ 87% *under these assumptions*.
- **Counterexample:** break-even at **23.25 h/day**; at **23.75 h/day** scheduled = 1,490 TU → **−30 TU** (more expensive), because startup and orchestration overhead are added to near-continuous compute.
- Meaning: separating compute from storage lets compute stop when idle; storage cost is the same either way. The saving depends entirely on the idle share of the day.

### Parts B–F — Scan comparison

- **Comparable question:** count + total fare over the *same* 72 rows: `trips.csv` vs Delta Bronze **version 0** (first delivery only). Using the current 144-row table would compare different populations — invalid.
- **Equal results:** both variants must return 72 trips and SAR 1,794.60, matching the Decimal oracle; payload hashes of the two populations must be equal.
- **Action, not lazy definition:** the timer includes `collect()`. Timing only `spark.read…` would measure nothing, because Spark is lazy until an action runs.
- **Balanced order:** 1 warm-up + 4 repeats per variant, alternating which runs first, to reduce order bias.
- **Plans:** the CSV plan reads text rows with a `FileScan csv`; the Delta v0 plan reads Parquet data files selected from the Delta log for version 0. Both end in an aggregate (`HashAggregate`). The plans describe *what* was read — they are not durations.

Observed timings (seconds, from my Colab output):

| Variant | Median | Min | Max |
|---|---:|---:|---:|
| CSV | 0.231 | 0.209 | 0.486 |
| Delta v0 | 2.272 | 1.679 | 2.741 |

Equal results observed: 72 rows, 72 non-null fares, SAR 1,794.60 for both. All four benchmark checks `True`. Report: `student/results/day01/day01_bronze_f0mj5baf/reports/benchmark.json`.

Reading: Delta v0 was slower on this tiny table (≈ 10× by median) because reading the transaction log and rebuilding the version-0 snapshot is a fixed overhead that outweighs scanning 72 rows. This does **not** fail the lab and does not mean Delta is slow in general.

**What this proves:** both formats returned identical results for the same 72 rows, and how long one small aggregate took on this machine.
**What it does not prove:** that Delta (or CSV) is faster in general, cloud cost, or behaviour at scale.

## Rerun and recovery

- A rerun produces different milliseconds (JVM warm-up, OS cache, Colab neighbours) but the **same aggregate and the same payload hashes** — the content contract is what must be stable, not the timings.
- The benchmark reads Delta v0 by version, so it is unaffected by the replayed batch in later versions.

## Decision and next step

- **Decision:** prefer **scheduled** compute for Masar's nightly batch reporting; re-evaluate if processing approaches continuous operation (> ~23 h/day) or if a low-latency SLA requires an always-on cluster.
- **Limitation observed:** with only 72 rows, fixed overheads dominate the timings, so the scan comparison is evidence of method, not of performance.
- **Next:** Day 2 builds Silver from the preserved Bronze receipts.
