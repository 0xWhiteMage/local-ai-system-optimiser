# Wave: entry 2002 (2026-12-25)

## 2002. epyc nps partitioning tradeoffs documented: nps1 default treats socket as uma, nps4 improves latency for numa-optimized applications only — vendor documentation — https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf
- Grade: A- (vendor documentation)
- Bucket: numa. Vendor confirmation that numa partitioning is application-dependent: the benefit accrues only to numa-aware software, everything else pays the partitioning cost. Bios-level and vendor-documented — but the optimum flips per application, the exact shape that keeps numa configuration advisory rather than automated. Matches the static-numa-partitioning-cost and per-application-optimum evidence.
