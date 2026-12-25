# Wave: entry 2561 (2026-12-25)

## 2561. cgroup v2 memory high throttle sleep schedule measured: penalty quadratic in overshoot, 160ms at 5 percent over, 640ms at 10 percent, 2 second cap at 17.7 percent — kernel source exact — operator measurement — https://devops-daily.com/posts/cgroup-v2-memory-high-vs-memory-max-measured
- Grade: A- (operator measurement against kernel source)
- Bucket: containers. The throttle mechanics exact: allocation sleep scales with the square of the memory high overshoot, clamped at 2 seconds per charge batch. Inference in a throttled container degrades predictably — latency penalties quantifiable from usage alone. Validates the project's cgroup memory detection with mechanism level detail: a container at 10 percent over high pays 640ms per allocation batch, invisible to every throughput metric.
