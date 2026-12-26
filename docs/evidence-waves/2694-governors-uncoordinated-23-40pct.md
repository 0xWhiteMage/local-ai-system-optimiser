# Wave: entry 2694 (2026-12-26)

## 2694. default dvfs governors make independent decisions costing 23-40 percent longer latency or 5-16.6 percent higher energy versus optimal frequency combinations — lack of cross-resource coordination during prefill and decode — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/136b9a13861308c8948cd308ccd02658-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpufreq. The strongest cpugov evidence yet: the problem is not any single governor's tuning but that cpu, gpu and memory-frequency governors decide independently — the cross-resource coordination gap itself costs 23-40 percent latency. Inference phases need different resource mixes (prefill compute, decode bandwidth) and no per-resource governor can see the phase. The corrective system is research-only — no shipping governor coordinates across resources — confirming cpugov correctly experimental while hardening the evidence that defaults are measurably suboptimal.
