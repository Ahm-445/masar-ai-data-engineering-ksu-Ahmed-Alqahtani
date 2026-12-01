# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

I observed 72 business trips: the same 72-trip file was delivered twice (batches base_001 and replay_002), so Bronze holds 144 receipts but only 72 distinct trip_id values. I keep all 144 receipts with their source metadata because Bronze must record what arrived, not what we think is correct: _batch_id and _ingested_at show two deliveries while the identical _source_sha256 proves the content was the same, so this is a redelivery, not new trips or fare revisions. Dropping rows in Bronze would hide how the data arrived and make it impossible to audit or reprocess; Silver will apply an explicit trip_id rule to keep one business record per trip.

## Evidence from my run

Lab 01 Bronze cell output: bronze_trip_receipts = 144, unique_trips = 72, drivers = 6, gps_events = 216; the sample rows show trip_id SYN_T0001 twice with _batch_id base_001 and replay_002 and the same _source_file. Reports: student/results/day01/day01_bronze_f0mj5baf/reports/bronze.json (all checks True) and student/results/day01/day01_metrics.json.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
