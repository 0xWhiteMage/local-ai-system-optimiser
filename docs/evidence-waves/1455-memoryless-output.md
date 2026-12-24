# Wave: entry 1455 (2026-12-24)

## 1455. production output lengths are memoryless exponential: remaining output is independent of tokens generated so far — production trace characterization — https://nllqi2fkfy-prod.usenix.org/system/files/nsdi26-xiang-servegen.pdf
- Grade: A (peer-reviewed production analysis)
- Bucket: workload-characterization. A strange and useful fact: LLM output lengths fit exponential distributions remarkably well — meaning the remaining output length is NOT conditioned on how much has been generated (memoryless). Output-length prediction for scheduling can't use progress within a generation; inputs fit Pareto+lognormal mixtures with fat tails. Serving scheduling must treat output length as a constant-hazard unknown.
