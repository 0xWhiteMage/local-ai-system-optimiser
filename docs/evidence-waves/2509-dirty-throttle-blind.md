# Wave: entry 2509 (2026-12-25)

## 2509. dirty page throttling blindly forces write threads to sleep at predetermined ratios: indiscriminate kernel memory management degrades buffered io — kernel measurement — https://doi.org/10.1109/iccd58817.2023.00078
- Grade: A- (peer-reviewed kernel measurement)
- Bucket: io-storage. The dirty-ratio mechanism documented as indiscriminate: throttling sleeps writers without regard to actual device capability. The dirty-writeback tuning evidence gains kernel-side mechanism: the ratio logic is workload-blind by design. Inference model-write and offload paths inherit these stalls — io behavior is kernel-policy-shaped, not hardware-shaped.
