# Day 5 — Lab 07 evidence notes

**Author:** Ahmed Alqahtani · **Lab 07 · Build and recover a validated serving release** · LO6, LO7, LO8

## Identity

| Item | Value |
|---|---|
| Lab | 07 — Gold release, controlled failure and recovery |
| Run date | 3 December 2026 |
| Repository | `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq`, notebook `day05/STUDENT.ipynb` |
| Environment | Google Colab CPU, Python 3.12, Java 17, Spark 3.5.8, Delta Lake 3.3.3 |
| Dataset manifest SHA-256 | `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` |
| Input | Approved Day 4 snapshot, restored from `day04_handoff.zip` |
| Release runs | first good `65af0d0bd56441b4bd600f89b650f479` · failed candidate `da3569a53d8c41988cb50f4839da9515` · rebuild `2d6317b6314b42e2a024235c42d6f1de` |

**Continuity note:** my partner's Day 3/4 evidence is in `results/day03/` and `results/day04/`. Because his Day 4 handoff was not available to me, I re-ran Day 3 and Day 4 from my own Day 2 handoff to produce the input for Day 5. That rerun gave the same business results: 75 trips, fare `23.00`, SAR 1,880.60, 219 receipts / 217 events, 82 → 7 quarantined → 75 approved, all checks true. See `results/day05/day03_metrics.json` and `results/day05/day04_metrics.json`.

## What ran

`day05/STUDENT.ipynb`: setup, Day 4 restore, then `run_recovery_exercise` (Lab 07), validated with `validate_stage_result('lab07_gold_recovery', …)`. No section was skipped.

## Evidence and interpretation

### The release protocol: pin → build → publish

1. **Pin:** record the selected Day 4 input versions in the release manifest.
2. **Build:** write all eight candidate Delta tables, then validate schemas, keys and reconciliations.
3. **Publish:** advance the release pointer **only** after every check passes.

Each Delta table has its own commit; the pointer is what makes the eight tables appear as one release to readers. This is not a single global transaction across eight tables.

### The eight products (release `2d6317b6…`)

| Product | One row represents | Rows |
|---|---|---:|
| `gold.zone_hourly_demand` | observed city and trip-start hour | 75 |
| `gold.driver_daily` | driver and local trip-start date | 18 |
| `bi.dim_zone` | city proxy | 3 |
| `bi.dim_driver` | synthetic driver | 6 |
| `bi.dim_date` | observed local date | 3 |
| `bi.fact_trips` | unique trip | 75 |
| `ai.zone_hourly_features` | city, cutoff and prediction hour | 3 |
| `ai.zone_hourly_labels` | city and prediction hour, with label status | 3 |

Every release check is true, among them: all eight `…_schema_and_keys`, `fact_grain_75`, `events_aggregated_before_join`, `foreign_keys_valid`, `gold_fact_totals_match`, `group_grains_reconcile`, `feature_availability_checked`, `feature_label_keys_aligned`, `labels_not_fabricated`.

**Aggregation changes row meaning:** 75 trip facts become 18 driver-days. Fewer rows is not lost data, because `trip_count` across the 18 `gold.driver_daily` rows sums to **75** (checked in the export). Averages are computed as `sum(total_duration_seconds) / sum(trip_count)`, never as a mean of group averages.

### Controlled failure and recovery (`reports/day05_recovery.json`)

| Step | Observed |
|---|---|
| Release 1 | `65af0d0b…` validated and selected |
| Candidate 2 | `InjectedFailure` — "Deliberate failure after table 1"; only `gold.zone_hourly_demand` was written; `committed_release_exists: false` |
| Pointer | `previous_pointer_preserved: true` — readers still saw release 1 |
| Rebuild | `2d6317b6…`, a new identity with identical per-table content hashes (e.g. `bi.fact_trips` `7bb537f7…`, `gold.zone_hourly_demand` `b382c3b4…` in both manifests) |

Checks: `injected_failure_observed`, `previous_release_preserved`, `rebuild_has_new_identity`, `content_equal` all **true**. Current pointer: `reports/day05_gold_latest.json` → manifest SHA-256 `286a7eff…`.

**What this proves:** a half-built candidate is never published; the last good release stays selected, and a rebuild reproduces the same business content.
**What it does not prove:** crash durability, or a recovery in an independent fresh environment. The report itself states it ran in the same Spark session.

## Rerun and recovery

Compare releases by contracts and content hashes, not by run IDs, timestamps or folder names. Two releases with different IDs here have identical table content. The full Delta state is in `day05_handoff.zip` on Drive; GitHub has only the manifests and reports.

## Decision and next step

Consumers read only through the release pointer, never from a candidate folder. A failed build leaves the previous release in place, and recovery means rebuilding and re-validating rather than editing tables by hand. Next is Lab 08: consume the selected release.
