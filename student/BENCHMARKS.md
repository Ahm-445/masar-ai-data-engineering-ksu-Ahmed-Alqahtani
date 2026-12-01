# Benchmark evidence

**Author:** Ahmed Alqahtani · **Day 1 · Lab 02**

This file keeps two things separate: (1) **hypothetical cost arithmetic** in teaching units and (2) **measured Spark scan timings**. Neither is a cloud bill or a performance guarantee.

## Measurement contract

| Item | Value |
|---|---|
| Question | How long does one aggregate (row count + fare total) take over the **same 72 logical rows** read from `trips.csv` vs **Delta Bronze version 0**? |
| Equal population | CSV = 72 rows; Delta snapshot `versionAsOf 0` = 72 rows (the first delivery only — *not* the 144-row table after replay). Payload hashes must match. |
| Equal result test | Result is checked against independent Decimal arithmetic. Expected aggregate: 72 trips, fare total SAR 1,794.60. |
| Environment | Google Colab CPU runtime, Python 3.12, Java 17, PySpark 3.5.8, delta-spark 3.3.3, `local[2]`. |
| Warm-up / repeats | 1 warm-up per variant, then 4 measured repetitions per variant, alternating CSV-first and Delta-first order. |
| Timing scope | Query construction + planning + Spark action + `collect()`. Excludes Spark startup, ingestion and installation. |
| Caching | No explicit DataFrame cache. OS, JVM and file-metadata caches are **not** controlled → repeated-read observation, not a cold-cache test. |
| Plans | `explain(mode="formatted")` saved to `reports/plans/csv.txt` and `reports/plans/delta_v0.txt`. |

## Observed values

### A. Cost model (hypothetical teaching units — TU, not SAR/USD)

Assumptions used (from `masar.cost.cost_report()`):

| Assumption | Value |
|---|---|
| Period | 30 days |
| Cluster size | 4 cores × 0.50 TU per core-hour |
| Always-on | 24 h/day → 720 h |
| Scheduled | 2 work h/day + 0.25 h startup/day → 67.5 h |
| Scheduling/orchestration overhead | +30 TU/month (scheduled only) |
| Storage | 100 GiB × 0.20 TU/GiB-month = 20 TU (same for both) |

| Scenario | Compute | Storage | Overhead | **Total** |
|---|---:|---:|---:|---:|
| Always-on | 1,440 | 20 | 0 | **1,460 TU** |
| Scheduled | 135 | 20 | 30 | **185 TU** |
| **Difference (always-on − scheduled)** | | | | **+1,275 TU** (≈ 87% lower for scheduled) |

**Counterexample — when scheduled stops being cheaper:** break-even is **23.25 work hours/day** (1,460 = 1,460). At **23.75 h/day** scheduled costs **1,490 TU**, i.e. **−30 TU** (30 TU *more* than always-on), because startup time and orchestration overhead are paid on top of almost-continuous compute.

Excluded from the model: provider prices, tax, egress, request fees, latency SLAs, production sizing.

### B. Spark scan timings (measured in Colab)

From the Lab 02 cell output (`reports/benchmark.json → measurements`), seconds:

| Variant | Median | Min | Max | Samples |
|---|---:|---:|---:|---:|
| CSV (72 rows) | _from my run_ | | | 4 |
| Delta v0 (72 rows) | _from my run_ | | | 4 |

Checks reported: `equal_source_populations`, `query_results_match_oracle`, `positive_measured_samples`, `query_plans_saved`.

## Limits

- **Tiny fixture:** 72 rows ≈ a few KB. Timings are dominated by Spark/JVM overhead, query planning and Delta log reading, not by data volume. The ranking can flip between runs.
- **One local machine, `local[2]`:** says nothing about distributed scaling, network storage or cluster autoscaling.
- **Uncontrolled caches:** OS/JVM caches warm up after the first read.
- **No cost link:** measured seconds were not converted into TU or money; the cost model above is assumption-based arithmetic only.
- Therefore I **do not** claim "Delta is faster" or "CSV is faster" — only what this run observed, under this contract.
