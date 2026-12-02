# Day 4 — Lab 06 evidence notes

## Identity

**Author:** Mohammed Alateeq · **Run date:** 2 December 2026

- Source commit: `f35bc8e2cae56729b763533003724ee49a6ed3a9`
- Environment: Google Colab CPU, Python 3.12, Java 17, Spark 3.5.8.
- Dataset: `MASAR_SMALL_V1`; manifest SHA-256: `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
- Quality run: `ec9b84148b40437ea4d131c5156777dc`; Great Expectations 1.7.0, policy `MASAR_QUALITY_V1`.

## What ran

Ran `run_quality_lab` in `day04/STUDENT.ipynb` after streaming. The helper validated the corrected Day 3 Silver snapshot, staged seven deliberate defects from quality_cases.csv, quarantined them and validated a separate clean candidate. GX validated a bounded Pandas snapshot; application logic controlled rejection and promotion. No quality phase was skipped.

## Evidence and interpretation

| Phase | Rows | Observed decision |
|---|---:|---|
| Trusted | 75 | PASS |
| Mixed candidate | 82 | REJECTED (expected) |
| Quarantine | 7 | Isolated |
| Rechecked | 75 | PASS / APPROVED |

All nine stage checks passed. 82 = 75 + 7; rejection rate is 8.54%. Each of these reasons occurred once: MISSING_TRIP_ID, INVALID_FARE, UNKNOWN_DRIVER, INVALID_TIMESTAMP, INVALID_DURATION, INVALID_DISTANCE, INVALID_CITY. The mixed batch had VOLUME_MISMATCH and ROW_RULE_FAILURE blockers. The approved total was SAR 1,880.60; the original Silver was untouched and approved business contents matched it. The failed candidate was never promoted. GX reports Data Docs generated for all three phases; the small Git export contains checkpoint JSON rather than the HTML site, so retain the full handoff.

The approved population has 25 trips each in Riyadh, Jeddah and Dammam. Total variation distance is 0.0 (threshold 0.10). Scenario source age is 33,540 s (limit 43,200 s); scenario delivery age is 240 s (limit 300 s). Both passed on the fixed reference clock 2026-06-04T03:04:00Z, not a live network latency measure.

Evidence: [quality report](../results/day04/day01_bronze_f0mj5baf/reports/day04_quality_latest.json), [mixed policy](../results/day04/day01_bronze_f0mj5baf/reports/day04_quality/ec9b84148b40437ea4d131c5156777dc/mixed_policy.json), [trusted GX](../results/day04/day01_bronze_f0mj5baf/reports/day04_quality/ec9b84148b40437ea4d131c5156777dc/gx_trusted/checkpoint_result.json), [mixed GX](../results/day04/day01_bronze_f0mj5baf/reports/day04_quality/ec9b84148b40437ea4d131c5156777dc/gx_mixed/checkpoint_result.json), [rechecked GX](../results/day04/day01_bronze_f0mj5baf/reports/day04_quality/ec9b84148b40437ea4d131c5156777dc/gx_rechecked/checkpoint_result.json), [metrics](../results/day04/day04_metrics.json).

## Rerun and recovery

The trusted and rechecked business contents match; this is a new candidate validation, not a second independent full execution. Retain the failed staging candidate `mini_lakehouse/staging/day04_quality/ec9b84148b40437ea4d131c5156777dc` and quarantine `mini_lakehouse/quarantine/day04/ec9b84148b40437ea4d131c5156777dc`. A full rerun creates separate run paths. Preserve previous evidence and restore the last successful handoff if the runtime is lost.

## Decision and next step

Only the approved snapshot `mini_lakehouse/silver/validated_day04/ec9b84148b40437ea4d131c5156777dc` may feed Day 5. Keep quarantine and source data unchanged. GX's 500-row collection bound is a classroom limit; this exercise does not establish production-scale quality performance or access enforcement.

## Daily question

See [REFLECTION.md](REFLECTION.md).
