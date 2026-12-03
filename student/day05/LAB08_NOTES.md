# Day 5 — Lab 08 evidence notes

**Author:** Ahmed Alqahtani · **Lab 08 · Consume BI and AI outputs, export and submit** · LO6, LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 08 — BI reconciliation, AI features/labels, CSV exports |
| Run date | 3 December 2026 |
| Repository | `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq`, notebook `day05/STUDENT.ipynb` |
| Environment | Google Colab CPU, Python 3.12, Java 17, Spark 3.5.8, Delta Lake 3.3.3 |
| Dataset manifest SHA-256 | `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Serving run | `a7b6819eaa8c4014a3c5995fa5e7a429`, reading release `2d6317b6314b42e2a024235c42d6f1de` |

## What ran

`run_serving_lab` validated with `validate_stage_result('lab08_serving', …)`, then my own reconciliation in the notebook: read the release, count tables, sum `fare_sar` over `bi.fact_trips`, sum `gps_event_count`, and count unobserved labels. I selected `completed_trips_24h` as the historical feature. No section was skipped.

## Evidence and interpretation

### Release versions and reconciliation (`results/day05/day05_metrics.json`)

| Measure | Observed |
|---|---|
| Products / CSV exports | **8 / 8** |
| Trips in `bi.fact_trips` | **75** |
| Total fare | **SAR 1,880.60** |
| GPS events (sum of `gps_event_count`) | **217** |
| AI feature / label rows | **3 / 3**, 3 labels `UNOBSERVED` |

All 16 serving checks are true (`reports/day05_serving_latest.json`).

### BI reconciliation per group, not just the total

| City | Trips | Fare SAR |
|---|---:|---:|
| Riyadh (`Z_RIYADH`) | 25 | 585.00 |
| Jeddah (`Z_JEDDAH`) | 25 | 625.20 |
| Dammam (`Z_DAMMAM`) | 25 | 670.40 |
| **Total** | **75** | **1,880.60** |

The groups sum exactly to the grand total. A wrong city could hide inside a correct total, which is why each group is checked.

### The GPS join boundary

Events are **counted per `trip_id` first, then left-joined** (`events_aggregated_before_join: true`). The fact table keeps 75 rows and records 217 distinct events, not the 219 transport messages. The three late trips stay with `gps_event_count = 0`; for example, `SYN_LATE001`: SAR 25.00, 0 events. Joining raw events to trips instead would repeat each fare once per event, so a 3-event trip would be counted 3 times.

### AI features: the decision time comes first

| City | `as_of_utc` (cutoff) | `prediction_hour_utc` | `completed_trips_24h` | `avg_duration_seconds_24h` |
|---|---|---|---:|---:|
| Riyadh | 2026-06-04 03:05Z (06:05 Riyadh) | 04:00Z (07:00–08:00 Riyadh) | 8 | 1,230 |
| Jeddah | same | same | 8 | 1,350 |
| Dammam | same | same | 8 | 1,470 |

- Inputs use only trips in the prior 24 h whose source data was available by the cutoff (`max_source_available_at_utc` = 03:00Z ≤ 03:05Z; `feature_availability_checked: true`).
- **Why `target_trip_count` cannot be an input:** it is the trip count of the *next* hour, which does not exist at 06:05. Using it as a feature would leak the future, and a model trained that way would look accurate only because it can see the answer.

### Labels: unknown is not zero

All three `ai.zone_hourly_labels` rows have `target_trip_count` = NULL and `label_status = UNOBSERVED`. In the CSV export a NULL is written as an **empty field** (`csv_null_representation`), and a consumer must not read that as 0 (`label_status: UNOBSERVED_NOT_ZERO`, `labels_not_fabricated: true`). With no observed outcomes there is no model training and no accuracy claim.

### Exports with their meaning

Eight CSV files in `results/day05/day01_bronze_f0mj5baf/reports/serving/a7b6819eaa8c4014a3c5995fa5e7a429/`, each with its row count and SHA-256 listed in `serving.json`. The CSVs are for inspection; the Delta schema and history live in the handoff archive.

### Row-count difference: fact vs feature table

`bi.fact_trips` has 75 rows and `ai.zone_hourly_features` has 3. No trips were lost: the fact grain is one trip, while the feature grain is one city × one cutoff × one prediction hour (3 × 1 × 1 = 3), and each feature row summarises 8 eligible trips.

**What this proves:** the selected release reconciles to 75 trips, SAR 1,880.60 and 217 events, per city and in total; features use only past data; and labels are not fabricated.
**What it does not prove:** model training or accuracy, Power BI connector execution, or public deployment (listed in the report's `not_proven`).

## Rerun and recovery

A rerun of the serving step creates a new run ID and export folder. The contract is the same counts, totals and content hashes from the same release. The full state is in `day05_handoff.zip` on Drive.

## Decision and next step

BI reads `bi.fact_trips` with its dimensions; AI reads `ai.zone_hourly_features` as inputs and keeps `ai.zone_hourly_labels` strictly as future targets. Next is the final submission: `PROJECT_README.md`, the repository URL, branch `main` and the final commit SHA.
