# Day 1 — Lab 01 evidence notes

**Author:** Ahmed Alqahtani · **Lab 01 · Land and inspect the raw feeds** · LO1, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 01 — Land and inspect raw feeds |
| Run date | 2026-12-01 |
| Repository | `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq` (fork of `almiyead-rgb/masar-ai-data-engineering-ksu`) |
| Environment | Google Colab CPU, Python 3.12.13, OpenJDK 17.0.19, PySpark 3.5.8, delta-spark 3.3.3 · workspace `day01_bronze_f0mj5baf` |
| Dataset | `data/masar-small-v1` (fixed synthetic course dataset, unchanged) |

Source file hashes from `manifest.json` (verified by the notebook before ingestion):

| File | Rows | SHA-256 |
|---|---:|---|
| `manifest.json` (dataset identity) | — | `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| `trips.csv` | 72 | `2f3aa3dafe78028e3ce15506af10129091ce8a11aa46b590a5b237c0fecc6f04` |
| `drivers.csv` | 6 | `0f5f5d32eafad309c437986c65df578f50abc147923153fa7e831ac532f7f8e0` |
| `gps.ndjson` | 216 | `5f9c4c39558681d3cec62189721e95526d7c61f757851a9ef1e2d8c1fc2af288` |

## What ran

`day01/STUDENT.ipynb`, in order:

1. Setup cell — version/readiness check (`outputs/runtime_preflight.json`).
2. Project cell — new workspace `outputs/day01_bronze_*`, note templates.
3. **Inspect the source** — `load_sources` + `profile_sources` → `reports/source_inspection.json`.
4. **Choose a business key** — tried `driver_id`, then `trip_id`.
5. **Preserve Bronze deliveries** — `ingest_feed` for trips, drivers, gps_events (batch `base_001`), then trips again (batch `replay_002`); `verify_bronze` → Bronze report; `record_bronze_success`.

No section was skipped.

## Evidence and interpretation

### Source inspection (step 3)

- Counts: **trips 72, drivers 6, gps_events 216**.
- Keys: `trip_id`, `driver_id`, `event_id` — each unique in its base file (0 duplicate key groups).
- Relations: 0 trips without a driver, 0 events without a trip, 0 invalid coordinates; every trip has exactly **3** GPS events.
- All checks `True`: `source_counts`, `unique_base_keys`, `base_top_level_complete`, `valid_links_and_coordinates`, `three_events_per_trip`, `base_city_set`.

### Business key (step 4)

- `driver_id` → **6** distinct values. A driver makes many trips, so it cannot identify a trip.
- `trip_id` → **72** distinct values = one per journey. **Business key for trips = `trip_id`.**

### Bronze tables (step 5)

| Table | Rows | Grain (what one row means) |
|---|---:|---|
| `bronze/trips` | **144** | one *received trip record* (receipt) — 72 from `base_001` + 72 from `replay_002` |
| `bronze/drivers` | **6** | one received driver record |
| `bronze/gps_events` | **216** | one received GPS observation |

- `trips.select("trip_id").distinct().count()` = **72** business trips.
- Bronze report checks (all `True`): `two_trip_deliveries`, `business_trip_count_unchanged`, `initial_snapshot_retained`, `payloads_and_source_hashes_preserved`, `real_delta_files_present`, `expected_totals`, `base_csv_columns_are_strings`. Reports: `student/results/day01/day01_bronze_f0mj5baf/reports/bronze.json` and `source_inspection.json`; metrics in `student/results/day01/day01_metrics.json`.
- Each Bronze row has four provenance columns: `_source_file`, `_source_sha256`, `_batch_id`, `_ingested_at`.
- Comparing the two rows of one trip (e.g. `SYN_T0001`): `_source_file` and `_source_sha256` are **identical** (same file, same content); `_batch_id` (`base_001` vs `replay_002`) and `_ingested_at` **differ** (different delivery runs). This proves it is a *redelivery*, not a new trip or a revised fare.

**What this proves:** the raw history is preserved exactly as delivered and every row can be traced to a file, a content hash and a batch.
**What it does not prove:** that any value is *correct* — Bronze applies no business validation.

## Quality risks

| # | Risk | Type | Evidence |
|---|---|---|---|
| 1 | **City label variants** — `" riyadh "` (4), `" jeddah "` (3), `" dammam "` (3): extra spaces and lower case. A naive `GROUP BY city` would produce 6 cities instead of 3. | **Observed** | 10 of 72 rows in `trips.csv` |
| 2 | **Repeated delivery** — the same 72 trips arrived twice; counting Bronze rows reports 144 trips (2× inflation). | **Observed** | Bronze 144 rows vs 72 distinct `trip_id` |
| 3 | **Grain trap on joins** — joining trips to GPS events (1 → 3) and summing `fare_sar` triples the revenue. | **Observed structure** (3 events per trip) → risk if misused | `three_events_per_trip = True` |
| 4 | **Late-arriving trips** — trips that start before midnight but arrive later would leave a daily report incomplete. | Hypothetical for today (handled Day 2) | `late_trips.csv` exists in the dataset manifest |
| 5 | **Invalid values** — missing `trip_id`, negative fare. | Hypothetical for today (Day 4 quality gate) | Not present in the base `trips.csv` |
| 6 | **Timezone** — timestamps carry `+03:00` while the Spark session uses UTC; date boundaries can shift. | Hypothetical | `start_ts` format, `spark.sql.session.timeZone = UTC` |

Source files were **not** modified to fix these; fixes belong in Silver.

## Rerun and recovery

- Re-running the notebook with an existing successful Bronze pointer **reuses** the workspace (`REUSE_BRONZE = True`) and does not ingest the same batches again, so Bronze stays at 144 rows.
- On rerun, counts and content hashes stay equal; `_ingested_at` and run/workspace IDs change — that is expected and is not a content change.
- Recovery: `outputs/day01_handoff.zip` saved to Drive (`MyDrive/Masar_Project`) restores the full Delta workspace for Day 2.

## Decision and next step

- **Decision:** keep both deliveries in Bronze (append, never overwrite) and use `trip_id` as the trip business key.
- **Observed issue carried forward:** city labels need trimming and case normalisation; duplicate receipts need an explicit rule (identical / later revision / conflict).
- **Next (Day 2):** build Silver with one row per accepted trip, typed and keyed, using dbt tests.
