# Wave: entry 4853 (2026-12-26)

## 4853. the kernel blindly forces write threads to sleep maintaining dirty pages at a predetermined ratio of total memory regardless of actual device capability making throttling proportional-to-ram not device — measurement — https://doi.org/10.1109/iccd58817.2023.00078

- Grade: B+ (controlled measurement, kernel implementation)
- Bucket: linux-memory. The throttling design flaw: dirty throttling scales with ram not storage speed making large-memory systems throttle later and harder than appropriate — device-blind. ram-proportional. structural.
