# Wave: entry 2254 (2026-12-25)

## 2254. cfs quota violates wysiwyg: applications size thread pools by visible cores but quota caps actual capacity — unpredictable bimodal performance, cpuset 31.8 percent better — measurement — https://doi.org/10.1109/scc.2019.00022
- Grade: A- (controlled measurement)
- Bucket: containers. The container-threading trap mechanized: runtimes read core count not quota, oversubscribe, then throttle — producing bimodal unpredictable performance. Correct fix is cpuset (visible cores match reality) or manual thread configuration. Explains erratic inference performance in containers and validates the cgroup detection: the environment can silently corrupt both performance and measurement.
