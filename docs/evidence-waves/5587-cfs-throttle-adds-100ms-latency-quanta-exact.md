# Wave: entry 5587 (2026-12-26)

## 5587. cfs bandwidth throttling adds up to 100 milliseconds per exhausted period because threads freeze until the next period begins making cpu limits produce discrete latency quanta not proportional slowdown — kernel mechanism documentation — https://anshul-kumar.com/papers/kumar-2026-golgi-resource-overcommitment.pdf

- Grade: A- (kernel mechanism + measurement)
- Bucket: cgroup-evidence. HIGH VALUE the cfs latency quantization: cpu limits punish in 100ms chunks making them catastrophic for latency sensitive inference — documented measured. protect target validation.
