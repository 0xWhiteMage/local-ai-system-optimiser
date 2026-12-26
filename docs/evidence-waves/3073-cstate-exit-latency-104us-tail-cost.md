# Wave: entry 3073 (2026-12-26)

## 3073. deep c-state exit costs 80-104 microseconds per wake: linux menu governor saves power at the cost of tail latency making it inappropriate for latency-sensitive services — measurement — https://skanev.org/papers/cal16carb.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: power-management. The idle-power latency tradeoff mechanized: sleep depth is bought with wake latency — power management decisions are latency decisions for bursty workloads. Inference serving idles between bursts exactly where exit costs hit hardest. Validates power tuning being workload-shaped: the same host wants deep sleep for batch work and shallow sleep for interactive serving.
