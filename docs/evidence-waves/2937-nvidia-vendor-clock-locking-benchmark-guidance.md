# Wave: entry 2937 (2026-12-26)

## 2937. nvidia vendor documentation: floating clocks confound inference measurement so lock clocks for benchmarking, but note throttling overrides the lock — the device behaves as floating when thermal or power limits engage — vendor documentation — https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/performance/hw-sw-environment.html

- Grade: A (vendor documentation)
- Bucket: measurement-methodology. Vendor-confirmed measurement-control requirement: clock locking is necessary but not sufficient — throttling silently reintroduces clock variance even under a lock, so power and thermal state must be monitored in parallel with any measurement. Explains cross-operator irreproducibility: two runs at the same locked clock differ when one throttles. Validates the project clock-ceiling design being explicit about the throttle-override behavior.
