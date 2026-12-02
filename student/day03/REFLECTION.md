# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

No. The fare remains SAR 23 because a revision-aware MERGE sets the approved value once. An identical revision is a replay, not another SAR 5 increase.

## Evidence from my run

Lab 04a (reports/day03_transactions.json): corrected fare SAR 23.00, Silver trips 75, total fares SAR 1880.60.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
