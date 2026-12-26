# Wave: entry 2824 (2026-12-26)

## 2824. cfs bandwidth control unnecessarily throttles processes due to runtime accounting mechanism: eliminating it gives up to 12 percent performance and reduces overhead 24x — kernel measurement — https://doi.org/10.1109/sbac-pad55451.2022.00044

- Grade: A- (peer-reviewed kernel measurement)
- Bucket: linux-cpu. The cpu-quota mechanism measured as broken: the accounting implementation itself causes throttling that fairness does not require — container cpu limits cost latency even when the cgroup is well-behaved. Static quota enforcement has implementation artifacts independent of its policy intent — the mechanism overhead is a hidden tax on every throttled container.
