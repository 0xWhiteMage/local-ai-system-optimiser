# Wave: entry 2463 (2026-12-25)

## 2463. cgroup cpu throttling increases as control period shrinks at fixed quota ratio: 6.8 percent of periods throttled at 100ms versus 49 percent at 10ms — measurement — https://doi.org/10.1109/sbac-pad55451.2022.00044
- Grade: A- (peer-reviewed measurement)
- Bucket: containers. The cgroup cpu-limit trap mechanized: throttling depends on period configuration, not just the quota ratio — smaller periods throttle more at identical nominal limits. Container cpu limits have a hidden configuration dimension that changes behavior without changing the headline number. Inference containers with default limits can throttle half the time — validates the cgroup-detection integration with mechanism evidence.
