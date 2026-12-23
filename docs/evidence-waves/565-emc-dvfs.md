# Wave: entries through 565 (2026-12-24)

565. memory-clock as first-order DVFS state (A- deployed measured governor): stepping memory clock 665.6 to 204 MHz raises latency +163-224% for EVERY workload including L2-resident compute — even DRAM-free kernels slow several-fold; EMC-blind DVFS misses 25-28% of deadline cycles vs 0.9% EMC-aware. Validates the prohibition on persistent memory-clock locking with measured cross-workload costs
