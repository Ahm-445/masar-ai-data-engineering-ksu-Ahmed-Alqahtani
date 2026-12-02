# Governance evidence

**Author:** Mohammed Alateeq · Day 4 · 2 December 2026

## Dataset and ownership

Use only the supplied synthetic `data/masar-small-v1` fixture for training in the SDA-DSC-214 Modern Data Engineering for AI Systems programme (SDAIA Academy / KSU). Manifest SHA-256: `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`. No real customer records or GPS traces may be added. The data owner approves purpose and access; the operator investigates failed runs; the steward reviews rules and defects; the downstream consumer selects approved snapshots. These are design responsibilities, not additional staffing requirements. In a real implementation, the steward and owner review rule changes before promotion.

## Lineage and access

Events: `gps.ndjson`, `gps_replay.ndjson` and `gps_late.ndjson` are acknowledged by the producer (source SHA-256 and per-message topic/partition/offset in receipts). Topic `masar-day04-020ec64150d24a16a0ed00e985f40551` feeds raw Delta `mini_lakehouse/bronze/gps_stream/020ec64150d24a16a0ed00e985f40551` using `checkpoints/day04/gps_020ec64150d24a16a0ed00e985f40551`. The 219 transport receipts become 217 distinct events in `mini_lakehouse/silver/gps_events_day04/020ec64150d24a16a0ed00e985f40551`. Evidence: [stream report](results/day04/day01_bronze_f0mj5baf/reports/day04_stream_latest.json) and [producer receipts](results/day04/day01_bronze_f0mj5baf/reports/day04/020ec64150d24a16a0ed00e985f40551/producer_gps.ndjson.json).

Trips: corrected Day 3 Silver (75 rows, SAR 1,880.60) feeds the isolated 82-row candidate `mini_lakehouse/staging/day04_quality/ec9b84148b40437ea4d131c5156777dc`. GX and policy reject it; seven records and their reasons go to `mini_lakehouse/quarantine/day04/ec9b84148b40437ea4d131c5156777dc`. A separate rechecked candidate passes and produces `mini_lakehouse/silver/validated_day04/ec9b84148b40437ea4d131c5156777dc` for Day 5. Evidence: [quality report](results/day04/day01_bronze_f0mj5baf/reports/day04_quality_latest.json), [mixed policy](results/day04/day01_bronze_f0mj5baf/reports/day04_quality/ec9b84148b40437ea4d131c5156777dc/mixed_policy.json).

Implemented: loopback-only broker, synthetic inputs, separate run paths, validation, quarantine and preserved reports. Proposed for real deployment: authentication, TLS, least-privilege roles, row-level policies and audited access. Restrict raw GPS and quarantine to authorized operators/stewards; permit consumers to read approved Silver and aggregated Gold without unnecessary raw identifiers. These permissions are proposals, not controls enforced by this lab. Do not expose the unauthenticated broker or commit credentials.

## Quality and retention

Reject the complete failed 82-row candidate, keep the seven invalid rows for diagnosis, and permit downstream use only after the new 75-row candidate passes. All nine quality checks passed; the intentional mixed failure remains recorded. Keep evidence and full handoffs through assessment and the organizer's review period. The broker's 168-hour setting is an exercise configuration, not a legal retention period; Delta retention is separate. Keep checkpoints and earlier archives; the handoff preserves Delta data/logs, reports, GX assets and Spark checkpoints but not Kafka broker storage. The small Git export excludes local raw tables, broker storage and the GX HTML site. When authorized retention ends, review and remove applicable local copies, archives and backups according to the responsible organization's policy; no erasure test was performed. Consult official SDAIA guidance before using real data. This synthetic exercise is not a legal compliance certificate.
