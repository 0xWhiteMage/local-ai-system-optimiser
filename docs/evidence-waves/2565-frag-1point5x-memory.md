# Wave: entry 2565 (2026-12-25)

## 2565. pytorch caching allocator requires 1.5x the peak memory due to fragmentation: 3.9gb workload fails below 6gb available, fragmentation is 23 percent of consumption — measurement — https://doi.org/10.1145/3652024.3665508
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. The fragmentation memory multiplier quantified: allocation pattern interleaving causes severe fragmentation that both wastes memory and degrades speed — blocking cuda free operations slow computation. Model memory requirements as documented understate real deployment requirements by half. Capacity planning must account for allocator behavior, not just tensor sizes.
