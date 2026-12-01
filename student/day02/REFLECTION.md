# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No. Silver should stay at 75 trips. My pipeline's business key is trip_id, and Silver is built by a key-based merge: a receipt only replaces the current row for its trip_id if it has a higher source revision, otherwise it is ignored. A replayed late file carries the same three trip_ids (SYN_LATE001-003) with identical business values, so it matches existing rows and inserts nothing. The replay is still recorded in Bronze as a new delivery (receipts 147 -> 150) because Bronze counts arrivals, while Silver counts business trips. If the rows had been appended instead of merged, the count would wrongly become 78 and fares would be double-counted.

## Evidence from my run

Lab 03b Silver cell: My PySpark result trips = 75, total_fare = 1875.60; Bronze trip receipts = 150 after the late redelivery. Scenario table in student/results/day02/day01_bronze_f0mj5baf/reports/day02_silver.json: late_batch 147 receipts / 75 trips, intentional_redelivery 150 receipts / 75 trips, same business digest 0d16e279... Lab 03 dbt cell: phase rows base 72, rerun 72, late 75, late_replay 75 (PASSED_DBT_NATIVE).

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
