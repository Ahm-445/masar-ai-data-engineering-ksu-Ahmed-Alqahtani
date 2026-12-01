# Day 2 — Lab 03 evidence notes

**Author:** Ahmed Alqahtani · **Lab 03 · Stage, validate and merge trusted Silver (+ dbt)** · LO3, LO4, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 03a (stage and validate) + 03b (merge late data) + dbt |
| Run date | 2026-12-01 |
| Repository | `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq` |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3, dbt-core 1.9.8, dbt-spark 1.9.1 |
| Dataset manifest SHA-256 | `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | Day 1 Bronze workspace `day01_bronze_f0mj5baf`, restored from `day01_handoff.zip` on Drive |
| Silver run ID | `c39a0dc6e9004ed3a264f15503991439` |
| dbt workspace | `dbt_validation_jb9nn06y` (isolated copy of Bronze) |

## What ran

`day02/STUDENT.ipynb`, in order:

1. Setup and restore of the Day 1 handoff.
2. **Lab 03a** — `run_staging_lab` → typed staging Delta tables + `reports/day02_staging_latest.json`.
3. **Lab 03b** — `run_incremental_lab` → five delivery scenarios, Silver Delta table `mini_lakehouse/silver/trips`, `reports/day02_silver.json`, `reports/day02_expected_vs_actual.json`; then my own PySpark reconciliation (count distinct `trip_id` + sum `fare_sar`).
4. **dbt** — `run_dbt_lab` → 4 phases × (stage run, gate tests, source freshness, build) + `docs generate`; report `reports/dbt_attempt.json`.

No section was skipped.

## Evidence and interpretation

### Lab 03a — Staging (receipt grain)

| Table | Rows | Grain |
|---|---:|---|
| `stg_trips` | 144 | one typed trip **receipt** (still 2 per trip — no dedup yet) |
| `stg_drivers` | 6 | one driver |
| `stg_gps` | 216 | one GPS event |

All checks `True`: `typed_values_match_source_oracle`, `drivers_unique_and_join_safe`, `gps_valid`, `counts_verified`, `delta_readback`.

What staging translated (Bronze stays unchanged):

- **City labels:** `" riyadh "`, `" jeddah "`, `" dammam "` → `Riyadh`, `Jeddah`, `Dammam` (the risk I recorded on Day 1).
- **Timestamps:** `+03:00` local strings → canonical UTC. Example from `day02_expected_vs_actual.json`: `SYN_T0001` start `06:00+03:00` → `2026-06-01T03:00:00Z`; `trip_date_local` stays `2026-06-01`.
- **Types:** `fare_sar`, `distance_km` → `decimal(12,2)` only if the text matches a strict number pattern; `duration_seconds` derived (e.g. `SYN_T0001` = 480 s).
- **Join safety:** driver keys are unique (6/6), so the trips → drivers join is many-to-one and cannot duplicate fares.

### Lab 03b — Five Silver scenarios (from `day02_silver.json`)

| Scenario | Bronze receipts | Silver trips | Delta version | Business digest |
|---|---:|---:|---:|---|
| Base + replay | 144 | 72 | 0 | `436a9e8c…` |
| Same-input rerun | 144 | 72 | 0 | `436a9e8c…` |
| Late batch (3 trips) | 147 | **75** | 1 | `0d16e279…` |
| Same-batch retry | 147 | 75 | 1 | `0d16e279…` |
| Intentional late redelivery | **150** | **75** | 1 | `0d16e279…` |

Checks `True`: `all_scenarios_match_independent_oracle`, `business_keys_unique`, `late_rows_retained`, `replay_preserves_business_content`, `actual_delta_files`.

My PySpark reconciliation: **75 distinct `trip_id`, total fare SAR 1,875.60**, Bronze receipts **150** (`day02_metrics.json`).

Interpretation:

- **Rerun is idempotent:** the same input left the business digest *and* the Delta version unchanged (v0 → v0). Not just the same count — the same content.
- **Late batch adds real trips:** `SYN_LATE001–003` (SAR 25 + 27 + 29 = **81.00**) → 1,794.60 + 81.00 = **1,875.60**.
- **Retry / redelivery add nothing to Silver:** receipts grow 147 → 150 (Bronze records every arrival), but Silver stays at 75 and the digest stays `0d16e279…`. The MERGE matches on `trip_id`, and a receipt replaces a row only if `source_revision` is higher.
- **Late arrival vs event date:** the late trips started at 23:55 Riyadh time on 1 June (`20:55Z`), so `trip_date_local = 2026-06-01`. They belong to the 1 June report even though they arrived later; the 3-day lookback on `_ingested_at` is what picks them up.

### dbt — same rules on an isolated copy

| Phase | Rows | Fare SAR | Digest |
|---|---:|---:|---|
| base | 72 | 1,794.60 | `436a9e8c…` |
| rerun | 72 | 1,794.60 | `436a9e8c…` |
| late | 75 | 1,875.60 | `0d16e279…` |
| late_replay | 75 | 1,875.60 | `0d16e279…` |

- Status: **`PASSED_DBT_NATIVE`**.
- Each phase: `run` staging (3 models) → **gate `test` 13/13 pass** → `source freshness` 3/3 **pass** (newest `_ingested_at` ≈ 1.3 h old; warn > 24 h, error > 48 h) → `build` **6 models success + 23 tests pass**.
- Tests in the final build: 16 generic (`not_null`, `unique` on keys and required fields) + 7 custom SQL (`assert_driver_relationship`, `assert_no_same_revision_conflicts`, `assert_mart_key`, `assert_mart_reconciliation`, `assert_stage_contract`, `assert_ingestion_contract`, `assert_dimension_and_gps_contract`).
- `docs generate`: 6 models + 3 sources documented.
- The dbt digests are **identical** to the PySpark digests, so both implementations produced the same business content.

**What this proves:** one row per `trip_id`, replays and retries are idempotent, late trips are included, and dbt's stated tests hold.
**What it does not prove:** that every business rule is correct — a passing test only proves its own condition (e.g. no fare *correction* has been applied yet; that is Day 3).

## Lineage (`source()` → `ref()`)

`bronze.trips / drivers / gps_events` → `stg_trips`, `stg_drivers`, `stg_gps` → `int_trip_candidates` (rank receipts per `trip_id` by `source_revision`, then `_ingested_at`) → `silver_trips` (incremental, 3-day ingestion lookback, keep only new or higher-revision rows) → `mart_city_daily` (trips and fares per city per local day).

## Rerun and recovery

- Rerun with the same input: same row count, same digest, same Delta version — content equality, not just count equality.
- Run IDs, `_ingested_at` and dbt invocation IDs change on each run; that is expected.
- Limit: a change arriving **outside** the 3-day lookback window would be missed by the incremental model; `reprocess_all=true` rebuilds from all history.
- Recovery: `day02_handoff.zip` saved to `MyDrive/Masar_Project` for Day 3.

## Decision and next step

- **Decision:** Silver business key = `trip_id`; precedence = higher `source_revision` wins, then latest `_ingested_at`; same revision with different values is a conflict to investigate (tested by `assert_no_same_revision_conflicts`), never picked at random.
- **Observed limitation:** row counts alone would not have caught a wrong fare — the business digest and the fare total are the real check.
- **Next (Day 3):** apply the approved correction (`SYN_T0001` SAR 18.00 → 23.00) exactly once with Delta MERGE and keep its history.
