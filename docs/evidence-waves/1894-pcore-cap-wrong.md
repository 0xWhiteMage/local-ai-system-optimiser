# Wave: entry 1894 (2026-12-25)

## 1894. capping threads at p-core count costs 18.5 percent of decode throughput on hybrid cpus: throughput peaks past the boundary, and oversubscription costs predictability not speed — cv 2.7 to 29 percent — thread scaling study — https://github.com/manunicholasjacob/edge-decode-thread-scaling
- Grade: A- (randomized-protocol measurement, self-recomputing artifact)
- Bucket: cpu-topology. The standard hybrid-cpu advice measured wrong: past-peak failure is variance collapse not throughput collapse — median falls 20% but worst runs hit 36% of peak. Headroom is the mechanism: spare logical processors absorb scheduler noise. And the measurement confound matters: ascending sweeps tie thread count to thermal/aging state, producing 15-61% spread on identical configurations — randomized measurement order is required for thread-scaling claims.
