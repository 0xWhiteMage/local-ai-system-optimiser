# Wave: entry 2716 (2026-12-26)

## 2716. nvidia tensorrt vendor documentation: power throttling makes short-window measurements unstable, gaps between inferences skew numbers, lock clocks for stability at lower average performance — vendor measurement guidance — https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/performance/hw-sw-environment.html

- Grade: A (vendor documentation)
- Bucket: measurement-methodology. NVIDIA's own measurement guidance confirms the power-cap measurement trap: throttling clocks fluctuate continuously so sub-20ms windows are noise, and clock-locking stabilizes measurement at the cost of measuring a different (lower) operating point. Vendor-grade support for interleaved drift-checked measurement: the stable measurement and the production behavior are different configurations, and documentation says so.
