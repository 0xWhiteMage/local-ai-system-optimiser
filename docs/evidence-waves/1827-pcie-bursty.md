# Wave: entry 1827 (2026-12-25)

## 1827. offload traffic uses only 8-27 percent of pcie capacity: bursty transfer patterns leave links idle 60 percent of the time below 2 gb/s — zero-offload and flexgen measured — turbobus measurement — https://doi.org/10.1145/3789240.3829130
- Grade: A (peer-reviewed measurement)
- Bucket: io-storage. The offload bottleneck is burstiness not bandwidth: average utilization is low because transfers clump, meaning the constraint is scheduling not the link. On-demand model loading adds 1.7-3x ttft because loading dominates the critical path. Reframes pcie upgrade decisions: before concluding the link is too slow, check whether the offload engine is actually using it — most aren't.
