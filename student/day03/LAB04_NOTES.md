# Day 3 — Lab 04 evidence notes

**Status: Completed — both native engine stages passed.**

## Identity

- Author: Mohammed Alateeq; course SDA-DSC-214, Modern Data Engineering for AI Systems.
- Run date: 2 December 2026. Labs 04a (transactions) and 04b (maintenance).
- Repository: `Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq`, notebook `day03/STUDENT.ipynb`.
- Source repository commit at setup: `6da4eb92bd824347934cfe4a1b39f829914482c6`.
- Environment: Google Colab CPU, Python 3.12, Java 17, Spark 3.5.8, Delta Lake 3.3.3.
- Dataset: MASAR_SMALL_V1, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
- Transactions run: `c7ec26f2b2c144ba8160c6b4af267441`; maintenance run: `25fe1c8e88e840398e6e0da48bada9ec`.

## What ran

I ran the notebook setup, restored the Day 2 handoff into a separate workspace, executed `run_transactions_lab` and `run_maintenance_lab`, validated both native stage results, recorded the measured metrics, and ran the reflection and export. The initial default Python runtime was unsupported; switching to Python 3.12 resolved setup. The Day 2 archive was not in the expected Drive folder, so I uploaded it and copied it to `/content/day02_handoff.zip`. Restoration created 893 files without modifying the original workspace. Both lab stages subsequently finished; no lab stage was skipped.

## Evidence and interpretation

The Silver grain is one current approved row per `trip_id`. A fare correction replaces a value rather than adding another business trip.

- [Day 2 metrics](../results/day03/day02_metrics.json): 75 trips and SAR 1,875.60 before correction.
- [Day 3 metrics](../results/day03/day03_metrics.json): 75 trips, SYN_T0001 fare SAR 23.00 and total SAR 1,880.60. The approved SAR 18 to SAR 23 correction increased the total by SAR 5 once.
- [Transactions report](../results/day03/day01_bronze_f0mj5baf/reports/day03_transactions.json): all six native checks true. Version 1 was read through time travel; the corrected snapshot is version 2. Identical and stale deliveries preserved 75 rows and the same business digest. The same-revision conflict was rejected. A mixed valid/invalid write with fare SAR -5.00 violated the nonnegative-fare constraint; the committed table remained unchanged.
- [Maintenance report](../results/day03/day01_bronze_f0mj5baf/reports/day03_maintenance_latest.json): all seven native checks true. An unexpected column was rejected without changing its committed copy. Approved schema evolution produced 75 rows, including 74 null surcharge values and one non-null surcharge. Compaction reduced active files from 4 to 1 and active size from 28,486 to 12,739 bytes, with business values preserved. The recovery copy went from 75 rows to 74 and back to 75; RESTORE created version 2. VACUUM retained 168 hours, ran in dry-run mode, and deleted zero files. Trusted Silver remained unchanged during the maintenance exercises.

## Rerun and recovery

The correction, identical replay and stale replay have versions 2, 3 and 4 but the same business digest `1321d375742d806a1f0fef82be9e2862af04f5d18f3a976792a6b1d9aa1b4383` and 75 rows. A new commit or timestamp does not imply changed business content. The recovery-copy digest after RESTORE matches its original digest, while the delete snapshot has 74 rows. The original corrected Silver remains at version 4. These observations establish business-content preservation for the tested inputs, not byte-identical transaction histories.

## Decision and next step

Use revision-aware MERGE rather than incrementing fares; reject conflicting same-revision values and invalid writes. Perform schema changes, compaction and recovery on isolated copies first. Keep the 168-hour retention setting and use VACUUM dry run before any destructive cleanup. Preserve the full Day 3 handoff for Day 4 rather than using the small GitHub evidence export as a state backup. This small single-runtime experiment does not establish a query speedup, actual expired-file deletion, concurrent-writer behavior, multi-table atomicity, crash durability under stress, or cloud deployment behavior.

## Daily question

See [REFLECTION.md](REFLECTION.md) for the original answer and observed metrics.
