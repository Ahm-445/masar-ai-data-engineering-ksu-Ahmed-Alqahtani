# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No, no trips were lost. The two tables have different grains. bi.fact_trips has one row per unique trip, so it holds all 75 trusted trips (SAR 1,880.60, 217 GPS events counted per trip before the join). ai.zone_hourly_features has one row per city, decision cutoff and prediction hour: 3 cities x 1 cutoff (2026-06-04 06:05 Riyadh) x 1 target hour (07:00-08:00) = 3 rows. Each feature row aggregates only the trips that were available by the cutoff in the prior 24 hours, so fewer rows means aggregation, not missing data. The matching label rows stay NULL with status UNOBSERVED because the target hour is the future; unknown is not zero, and it must never be used as an input.

## Evidence from my run

Lab 08 serving cell: table_counts bi.fact_trips = 75 and ai.zone_hourly_features = 3; trip_count = 75, total_fare_sar = 1880.60, gps_events = 217; Selected historical feature completed_trips_24h printed one value per city; the future label example shows target_trip_count = None with label_status UNOBSERVED. Report: day05_metrics.json and reports/day05_gold_latest.json.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
