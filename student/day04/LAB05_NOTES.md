# Day 4 — Lab 05 evidence notes

## Identity

**Author:** Mohammed Alateeq · **Run date:** 2 December 2026

- Source commit: `f35bc8e2cae56729b763533003724ee49a6ed3a9`
- Environment: Google Colab CPU, Python 3.12, Java 17, Spark 3.5.8.
- Dataset: `MASAR_SMALL_V1`; manifest SHA-256: `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
- Streaming run: `020ec64150d24a16a0ed00e985f40551`; Kafka target version 4.0.2, local loopback broker.

## What ran

Ran `day04/STUDENT.ipynb`: setup, Day 3 restore, local Kafka startup and `run_stream_lab`. The exercise used Kafka producer acknowledgments, Spark Structured Streaming availableNow and Delta append storage. No streaming phase was skipped.

## Evidence and interpretation

| Phase | Transport receipts | Distinct event IDs |
|---|---:|---:|
| Base | 216 | 216 |
| Clean restart | 216 | 216 |
| Replay | 218 | 216 |
| Late event | 219 | 217 |

All 13 reported checks passed. Transport identity is topic/partition/offset; business identity is event_id. The two intentional replay messages have new transport identities but do not create new business events. The late event SYN_E_LATE001 is new and retained. The deduplicated snapshot is produced by a batch read after streaming, not stateful streaming deduplication. All events link to trusted trips, and producer/consumer offsets and source text reconcile.

Evidence: [stream report](../results/day04/day01_bronze_f0mj5baf/reports/day04_stream_latest.json), [base producer receipts](../results/day04/day01_bronze_f0mj5baf/reports/day04/020ec64150d24a16a0ed00e985f40551/producer_gps.ndjson.json), [restart report](../results/day04/day01_bronze_f0mj5baf/reports/day04/020ec64150d24a16a0ed00e985f40551/consumer_restart.json), [replay report](../results/day04/day01_bronze_f0mj5baf/reports/day04/020ec64150d24a16a0ed00e985f40551/consumer_replay.json), [late report](../results/day04/day01_bronze_f0mj5baf/reports/day04/020ec64150d24a16a0ed00e985f40551/consumer_late.json).

## Rerun and recovery

The base and clean restart shared query ID `1639710d-7ffc-451e-a5fc-9f8f316fdd75`, checkpoint `checkpoints/day04/gps_020ec64150d24a16a0ed00e985f40551` and business digest; the execution IDs changed from `1c175af6-5837-4eed-a359-82a36a90f3a0` to `efae5702-d7cb-401c-9049-8352f55dbe36`. Restart consumed zero new messages. Replay preserved the business digest; the late event changed it. A full new experiment would use a new topic and checkpoint. If the runtime is deleted, restore Day 3 and start a new experiment; do not reuse an old checkpoint on a recreated broker. This run did not test crash recovery, failover or watermarks.

## Decision and next step

Keep all receipts in Bronze (`mini_lakehouse/bronze/gps_stream/020ec64150d24a16a0ed00e985f40551`) and use only distinct events in Silver (`mini_lakehouse/silver/gps_events_day04/020ec64150d24a16a0ed00e985f40551`). Do not combine the Day 1 GPS batch with these events and count them twice. The experiment uses a small local fixture, not production-scale throughput. Proceed to the quality gate.

## Daily question

See [REFLECTION.md](REFLECTION.md).
