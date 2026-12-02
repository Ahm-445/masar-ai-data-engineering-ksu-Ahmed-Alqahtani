# Architecture decision log

**Author:** Ahmed Alqahtani · **Course:** SDA-DSC-214 Modern Data Engineering for AI Systems (SDAIA Academy · KSU) · **Day 1**

## Decision

**Choice:** a small **Lakehouse** — open Delta Lake tables on file storage, processed by Spark, organised as Bronze → Silver → Gold.

**Context.** Masar (a fictional transport company) receives three raw feeds: trips (CSV, 72 rows), drivers (CSV, 6 rows) and GPS events (NDJSON, 216 rows). Consumers are city reports (BI) and AI features. The business questions are:

1. *Count* — how many trips happened in each city, even when a file is delivered twice or arrives late?
2. *Trust* — which fare value is currently approved after a correction?
3. *Trace* — can every reported number be traced back to a file, a batch and a rule?

**Alternative considered:** a **simpler cloud data warehouse** (load the CSV files into modelled warehouse tables and report from SQL).

## Reason and evidence

| Requirement (from the brief and my source inspection) | Why it points to a Lakehouse |
|---|---|
| Mixed formats: CSV for trips/drivers, nested NDJSON for GPS (`location.lat/lon`) | Lake storage keeps every raw format unchanged; Delta adds tables on top. |
| Same trips file delivered twice (144 receipts → 72 business trips) | Bronze must keep *every* arrival with provenance; the dedup rule belongs in Silver. Append-only Delta history keeps both deliveries. |
| Corrections must change a fare once, with history (Day 3) | Delta provides ACID `MERGE`, a transaction log and time travel. |
| Streaming GPS events (Day 4) and AI features (Day 5) | The same storage path serves batch, streaming and AI consumers. |
| Traceability | Bronze adds `_source_file`, `_source_sha256`, `_batch_id`, `_ingested_at` to every row. |

Course outcomes: **LO1** (compare architectures for a stated use case), **LO2** (compute–storage separation and cost), **LO8** (start the Mini-Lakehouse with preserved raw receipts).

Observed source facts from my inspection (`profile_sources` on `data/masar-small-v1`):

- 72 trips / 6 drivers / 216 GPS events; every trip has exactly 3 GPS events; no orphan links; no invalid coordinates.
- `trip_id` is unique in the base file; `driver_id` has only 6 distinct values, so it is **not** a trip key.
- 10 of 72 trip rows carry non-standard city labels (`" riyadh "` ×4, `" jeddah "` ×3, `" dammam "` ×3) → raw data is *not* report-ready, so a curated layer is required.

## Consequences

| Trade-off | Effect of the Lakehouse choice |
|---|---|
| **Complexity** | Higher than a warehouse: Spark sessions, Delta JARs, Java 17, table maintenance (`OPTIMIZE`/`VACUUM`). The team must understand layers and grain. |
| **Cost** | Compute and storage are separate, so compute can be scheduled and stopped. In my cost model (hypothetical teaching units, not SAR/USD) scheduled operation costs **185 TU/month vs 1,460 TU** always-on. Storage (20 TU) is paid either way. |
| **Reliability** | Delta gives atomic commits and versioned history, but **ACID does not make data correct** — validation rules (Silver, Day 2–4) are still my responsibility. |
| **Privacy** | Raw GPS traces are location data. Bronze keeps them unchanged, so access to Bronze must be restricted and retention defined (Day 4 governance). This dataset is synthetic (`synthetic: true`). |

**Condition that would make me choose a simpler warehouse instead:**
if Masar had only structured, single-format batch files, no streaming events, no need to keep raw re-deliveries, and only SQL/BI consumers (no AI features) — and the team had SQL skills but no Spark skills — a managed warehouse would give the same reports with less operational effort.

There is no universal winner; this choice is driven by mixed formats, replay/correction history and the AI consumers.

---

## Day 2 decision — ELT and Silver rules

**Choice:** **ELT** (Extract → Load → Transform). Raw receipts are loaded into Bronze first; typing, cleaning and deduplication happen inside the platform (staging → Silver).
**Alternative considered:** ETL (clean before loading). I would choose ETL if a field must never land in the platform (e.g. personal data that is prohibited) or if the target only accepts transformed input.

**Reason and evidence:**

- Every Silver rule can be checked against the preserved Bronze evidence: the 10 non-standard city labels are still visible in Bronze, while Silver shows `Riyadh`, `Jeddah`, `Dammam`.
- Bronze grew 144 → 147 → 150 receipts across deliveries, while Silver stayed 72 → 75 → 75 trips with the same business digest — arrivals and business facts are kept apart.

**Silver contract I apply:**

| Rule | Decision |
|---|---|
| Grain / key | exactly one row per `trip_id` |
| Precedence | higher `source_revision` wins, then latest `_ingested_at`; same revision with different values = conflict to investigate |
| Fare | `decimal(12,2)` SAR; zero allowed, negative rejected |
| Time | canonical UTC; business date = trip start in Asia/Riyadh |
| Driver | every trip must match a unique `driver_id` (many-to-one join) |
| Incremental | 3-day lookback on `_ingested_at` limits what is *read*; the `trip_id` MERGE decides what is *kept* |

**Consequences:** raw data is stored before it is cleaned, so Bronze needs access control and a retention rule. A change arriving outside the 3-day window would be missed unless `reprocess_all` is run.

## Day 3 — Revision-aware corrections and safe maintenance

**Author:** Mohammed Alateeq · 2 December 2026

Use revision-aware Delta MERGE to replace the approved fare, not add its difference repeatedly. Reject conflicting payloads at the same revision and invalid negative fares. The native run retained 75 trips, corrected SYN_T0001 to SAR 23.00, and reported SAR 1,880.60 in total. Identical and stale replays preserved business content. Test schema evolution, OPTIMIZE and RESTORE on isolated copies; use VACUUM dry run with 168-hour retention. Keep the full handoff for continuation. These checks do not establish concurrent-writer or crash-stress behavior.

Evidence: [transactions](results/day03/day01_bronze_f0mj5baf/reports/day03_transactions.json), [maintenance](results/day03/day01_bronze_f0mj5baf/reports/day03_maintenance_latest.json), [metrics](results/day03/day03_metrics.json).

## Day 4 — Separate receipts from events and gate downstream data

**Author:** Mohammed Alateeq · 2 December 2026

Preserve 219 transport receipts for traceability, but use 217 distinct business events. The clean restart retained 216/216 and replay added two receipts without new business events. Reject the whole 82-row mixed candidate; quarantine seven rows with reasons and validate a separate 75-row snapshot before approval. Only the approved snapshot feeds Day 5; fares remain SAR 1,880.60. Keep raw and quarantine access restricted in the proposed design; local lab checks do not enforce multi-user access. Preserve the full handoff.

Evidence: [stream report](results/day04/day01_bronze_f0mj5baf/reports/day04_stream_latest.json), [quality report](results/day04/day01_bronze_f0mj5baf/reports/day04_quality_latest.json), [governance](GOVERNANCE.md).
