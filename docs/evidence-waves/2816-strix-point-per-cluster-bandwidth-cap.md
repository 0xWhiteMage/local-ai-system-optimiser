# Wave: entry 2816 (2026-12-26)

## 2816. strix point per-cluster bandwidth caps: single cluster reads cap at 62 gb/s despite 120 gb/s theoretical — need both clusters loaded to saturate memory controller — microarchitecture analysis — https://chipsandcheese.com/p/amds-strix-point-zen-5-hits-mobile

- Grade: A- (microarchitecture measurement)
- Bucket: amd-platform. The bandwidth topology beneath the spec sheet: theoretical memory bandwidth is unreachable from one cpu cluster — fabric port widths cap per-cluster access at half the controller's capability. Thread placement determines whether bandwidth-bound workloads can even reach the memory system. Low-thread-count inference on one cluster is fabric-capped before it is memory-capped.
