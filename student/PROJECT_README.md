# Masar Mini-Lakehouse — our project

**Team:** Ahmed Alqahtani · Mohammed Alateeq
**Course:** Modern Data Engineering for AI Systems (SDA-DSC-214) · King Saud University · December 2026

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).

**What we implemented:** we ran the five daily stages end to end in Google Colab on the fixed synthetic dataset, made our own business-key, architecture, cost, governance and release decisions, and recorded every observed result with its report in this repository.

## Business problem

Masar is a fictional transport company. Its trip reports disagree because the same data does not arrive cleanly:

- **Repeated deliveries:** the same 72-trip file arrived twice (144 receipts). Counting rows would report twice as many trips.
- **Late trips:** three trips from 1 June arrived days later. A report filtered by arrival day would miss them.
- **Corrections:** an approved fare correction (SYN_T0001: SAR 18 → 23) must be applied once, never added again on replay.
- **Messy and invalid values:** non-standard city labels, plus deliberately defective rows (missing ID, negative fare, unknown driver…).
- **Event streams:** GPS messages can be replayed or arrive late; a message is not the same as a business event.

Our pipeline turns these deliveries into trusted, traceable products: **one row per trip (75 trips, SAR 1,880.60)**, **217 distinct GPS events**, eight Gold/BI/AI products, CSV exports with contracts, and evidence that every number can be traced to a file, a batch and a rule.

## Architecture

```
Raw files (CSV / NDJSON, unchanged)
   │  Spark ingest + provenance columns (_source_file, _source_sha256, _batch_id, _ingested_at)
   ▼
Bronze  (Delta, append-only receipts: 144 → 150 trip receipts)
   │  staging: types, UTC timestamps, city labels · dedup by trip_id · revision-aware MERGE
   ▼
Silver  (Delta, one row per trip: 72 → 75; correction v2 → SAR 1,880.60)
   │  Kafka → Spark Structured Streaming → Delta (219 receipts → 217 events)
   │  Great Expectations + policy gate: 82-row candidate rejected, 7 quarantined, 75 approved
   ▼
Gold / BI / AI  (8 Delta products, release manifest, CSV exports with contracts)
```

| Tool | Role in our project |
|---|---|
| **Spark (PySpark 3.5.8)** | All computation: ingestion, staging, merges, streaming, Gold builds |
| **Delta Lake 3.3.3** | Table storage with ACID commits, versions, time travel, MERGE, constraints, OPTIMIZE/RESTORE/VACUUM |
| **dbt (core 1.9.8, spark 1.9.1)** | Same Silver rules as SQL models (`source()`/`ref()`), 23 tests + source freshness |
| **Kafka 4.0.2** | Local GPS event transport (topic/partition/offset = transport identity) |
| **Great Expectations 1.7.0** | 25 expectations on Silver candidates; failing candidates are never promoted |

**Where it runs:** Google Colab CPU (Python 3.12, Java 17), `local[2]`, Kafka on loopback only. **Recovery copy:** each day's full `dayNN_handoff.zip` (Delta files and logs, checkpoints, reports) in Google Drive `MyDrive/Masar_Project`; GitHub holds only the small evidence bundle.

Decisions and trade-offs: [DECISIONS.md](DECISIONS.md) · measurements: [BENCHMARKS.md](BENCHMARKS.md) · governance: [GOVERNANCE.md](GOVERNANCE.md).

## How to run

1. Open each notebook in Colab with a **Python 3.12 CPU** runtime and run its cells in order:
   [Day 1](../day01/STUDENT.ipynb) · [Day 2](../day02/STUDENT.ipynb) · [Day 3](../day03/STUDENT.ipynb) · [Day 4](../day04/STUDENT.ipynb) · [Day 5](../day05/STUDENT.ipynb)
2. Each notebook loads this repository (`PROJECT_REPOSITORY = "Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq"`).
3. **Before Day N (N > 1):** put `day(N-1)_handoff.zip` in `MyDrive/Masar_Project` (or upload it to `/content` with its original name). The notebook restores it into a separate workspace; do not rerun an earlier day over a later state.
4. Run the reflection cell, then the save cell: it writes `dayNN_github.zip` (small evidence for GitHub) and `dayNN_handoff.zip` (full state for Drive).

Environment record: `results/day01/runtime_preflight.json` · Dataset `MASAR_SMALL_V1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.

## Repository structure

```text
masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq/
├── README.md                    # course overview + link to this write-up
├── MASAR_ALL_LABS.ipynb         # all five executed notebooks combined, with outputs
├── data/masar-small-v1/         # fixed synthetic dataset (unchanged)
│   ├── trips.csv, drivers.csv, gps.ndjson          # base feeds
│   ├── late_trips.csv, correction.csv              # late arrivals, approved fare revision
│   ├── gps_replay.ndjson, gps_late.ndjson          # stream replay and late event
│   ├── quality_cases.csv, schema_change.csv        # defect and schema-change cases
│   └── manifest.json                               # file hashes = dataset identity
├── day01/ … day05/              # one folder per day
│   ├── STUDENT.ipynb            # our executed notebook (run in Colab)
│   ├── README.md, CONCEPTS.md, COMPLETION.md       # day guide and checks
│   └── labs/labNN/              # lab brief + walkthrough
│       (day02/dbt/ = dbt models, tests and profiles · day05/sql/ = BI query)
├── src/masar/                   # course pipeline code called by the notebooks
│   ├── sources.py, bronze.py                       # Day 1: inspect + Bronze ingest
│   ├── silver.py, dbt_lab.py                       # Day 2: staging, MERGE, dbt
│   ├── delta_lab.py                                # Day 3: corrections + maintenance
│   ├── streaming.py, kafka_local.py, quality_gate.py   # Day 4: Kafka + GX gate
│   └── serving.py                                  # Day 5: Gold/BI/AI release
├── student/                     # ★ our work
│   ├── PROJECT_README.md        # this file
│   ├── DECISIONS.md             # architecture and design decisions (Days 1–4)
│   ├── BENCHMARKS.md            # cost model, scan timings, compaction
│   ├── GOVERNANCE.md            # ownership, lineage, access, retention
│   ├── day01/ LAB01_NOTES.md, LAB02_NOTES.md, REFLECTION.md
│   ├── day02/ LAB03_NOTES.md, REFLECTION.md
│   ├── day03/ LAB04_NOTES.md, REFLECTION.md
│   ├── day04/ LAB05_NOTES.md, LAB06_NOTES.md, REFLECTION.md
│   ├── day05/ LAB07_NOTES.md, LAB08_NOTES.md, REFLECTION.md
│   └── results/dayNN/           # small evidence exported from each Colab run
│       ├── dayNN_metrics.json   # headline numbers per day
│       ├── day01_bronze_*/reports/          # stage reports (Bronze → Silver → Delta → stream/quality → serving)
│       │   └── serving/*/*.csv              # Day 5: the 8 product exports + serving.json
│       ├── day01_bronze_*/mini_lakehouse/serving_releases/*/release.json   # release manifests
│       └── dbt_validation_*/    # dbt run results, tests, freshness, docs
├── docs/, project/, assessment/ # course guides, submission rules, rubric
├── templates/                   # original note templates
├── expected/, evidence/         # instructor reference outputs (not our runs)
└── scripts/, tests/, infrastructure/, site/   # course tooling
```

Full Delta tables, checkpoints and logs are not in Git. They are in each day's `dayNN_handoff.zip` in Google Drive.

## Our observed results

| Stage | Our observed result | Evidence |
|---|---|---|
| **Bronze** (Day 1) | 144 trip receipts, 72 unique trips, 6 drivers, 216 GPS events; 7/7 Bronze checks true. CSV vs Delta v0 scan on equal 72 rows: medians 0.231 s vs 2.272 s (tiny fixture, no speed claim). Cost model: 1,460 vs 185 TU, break-even 23.25 h/day | [bronze.json](results/day01/day01_bronze_f0mj5baf/reports/bronze.json) · [benchmark.json](results/day01/day01_bronze_f0mj5baf/reports/benchmark.json) · [Lab 01](day01/LAB01_NOTES.md) · [Lab 02](day01/LAB02_NOTES.md) |
| **Silver and dbt** (Day 2) | 75 trips, SAR 1,875.60, 150 receipts; five scenarios 72/72/75/75/75; dbt `PASSED_DBT_NATIVE`, phases 72/72/75/75, 13/13 gate tests and 23 build tests pass; PySpark and dbt digests identical | [day02_silver.json](results/day02/day01_bronze_f0mj5baf/reports/day02_silver.json) · [dbt_attempt.json](results/day02/dbt_validation_jb9nn06y/reports/dbt_attempt.json) · [Lab 03](day02/LAB03_NOTES.md) |
| **Delta correction** (Day 3) | SYN_T0001 SAR 18 → 23 once; 75 trips, SAR 1,880.60; identical and stale replays keep the same digest; same-revision conflict and negative fare rejected; 6/6 transaction and 7/7 maintenance checks | [day03_transactions.json](results/day03/day01_bronze_f0mj5baf/reports/day03_transactions.json) · [maintenance](results/day03/day01_bronze_f0mj5baf/reports/day03_maintenance_latest.json) · [Lab 04](day03/LAB04_NOTES.md) |
| **Streaming and quality** (Day 4) | Receipts 216/216/218/219 → distinct events 216/216/216/217 (13/13 checks); 82-row candidate fails GX (12/25), 7 quarantined, new 75-row candidate passes 25/25, SAR 1,880.60 | [streaming](results/day04/day01_bronze_f0mj5baf/reports/day04_stream_latest.json) · [quality](results/day04/day01_bronze_f0mj5baf/reports/day04_quality_latest.json) · [Lab 05](day04/LAB05_NOTES.md) · [Lab 06](day04/LAB06_NOTES.md) |
| **AI/BI and final release** (Day 5) | 8/8 products and CSV exports; 75 trips, SAR 1,880.60 (Riyadh 585.00, Jeddah 625.20, Dammam 670.40), 217 GPS events counted per trip before the join; 3 feature rows (8 eligible trips per city, cutoff 06:05 Riyadh) and 3 labels NULL/UNOBSERVED; injected candidate failure kept release 1 selected, and the rebuild had a new ID with identical content; 16/16 serving checks | [serving](results/day05/day01_bronze_f0mj5baf/reports/day05_serving_latest.json) · [recovery](results/day05/day01_bronze_f0mj5baf/reports/day05_recovery.json) · [exports](results/day05/day01_bronze_f0mj5baf/reports/serving/a7b6819eaa8c4014a3c5995fa5e7a429/serving.json) · [Lab 07](day05/LAB07_NOTES.md) · [Lab 08](day05/LAB08_NOTES.md) |

## Five daily reflections

| Day | Question (short) | Our answer |
|---|---|---|
| 1 | 144 receipts but 72 trip IDs — how many trips? | [day01/REFLECTION.md](day01/REFLECTION.md) |
| 2 | Same late file again — 78 trips? | [day02/REFLECTION.md](day02/REFLECTION.md) |
| 3 | Same approved correction again — SAR 28? | [day03/REFLECTION.md](day03/REFLECTION.md) |
| 4 | 82-row candidate fails — how to approve 75? | [day04/REFLECTION.md](day04/REFLECTION.md) |
| 5 | 75 fact rows vs 3 feature rows — 72 trips lost? | [day05/REFLECTION.md](day05/REFLECTION.md) |

## Governance and limitations

- **Synthetic data only:** the fixed `masar-small-v1` fixture (`synthetic: true`). No real customer records, personal GPS traces or credentials are in this repository.
- **Purpose and ownership:** training use within SDA-DSC-214; owner/operator/steward/consumer roles and lineage are documented in [GOVERNANCE.md](GOVERNANCE.md).
- **Executed controls:** provenance columns, revision-aware MERGE, Delta constraints, dbt tests, GX quality gate with quarantine, loopback-only broker, validated release pointer.
- **Design decisions only (not enforced here):** authentication/TLS, least-privilege roles, row-level access, legal retention periods.
- **Limits:** a tiny single-machine fixture — no claims about production scale, cloud cost, concurrency, crash durability or query speed-ups. The AI labels for the target hour are **unobserved (NULL)**: no model was trained and no accuracy is claimed.
- **Known gaps:** the Day 3 notebook's setup cell output was cleared before saving; the stage outputs and reports below it are present. Days 3–4 were run by Mohammed Alateeq (evidence in `results/day03`, `results/day04`); because his Day 4 handoff was not available for Day 5, Ahmed re-ran Days 3–4 from the Day 2 handoff with identical business results (see [Lab 07 notes](day05/LAB07_NOTES.md)).

## Final version

Repository URL: https://github.com/Ahm-445/masar-ai-data-engineering-ksu-Ahmed-Alqahtani-Mohammed-Alateeq

Branch: `main`

Commit SHA: the final commit ID is sent with the private submission (a commit cannot contain its own SHA).
