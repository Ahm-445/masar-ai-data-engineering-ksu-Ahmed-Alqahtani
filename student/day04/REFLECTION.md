# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

Reject the entire failed candidate, quarantine the invalid rows with their reasons, and build a new candidate from the remaining rows. Approve it only after the quality gate passes again.

## Evidence from my run

Lab 06 (reports/day04_quality_latest.json): candidate rows 82, quarantined rows 7, approved rows 75, approved fare total SAR 1880.60.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
