# Wave: entry 2919 (2026-12-26)

## 2919. thread oversubscription costs reliability not speed: at 18 threads coefficient of variation jumps 2.7 to 29.4 percent while median falls only 20.8 — capping at p-cores costs 18.5 percent throughput — randomized measurement — https://github.com/manunicholasjacob/edge-decode-thread-scaling

- Grade: B+ (controlled randomized measurement)
- Bucket: cpu-inference. The variance-not-median signature of oversubscription quantified: throughput medians degrade gently past the thread optimum but run-to-run predictability collapses — tail latency, not throughput, is the oversubscription cost. Standard guidance to cap at performance-core count is measurably wrong on hybrid cpus, costing 18.5 percent. The right thread count is a measurement, and the failure mode past it is jitter.
