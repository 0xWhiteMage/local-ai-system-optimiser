# Wave: entry 3342 (2026-12-26)

## 3342. dcgm gpu utilization moves only 88.6 to 99.2 percent while serving degrades from zero queueing to 86 waiting requests and 14.8 preemptions per second: device telemetry cannot drive autoscaling — measurement — https://doi.org/10.60087/jaigs.v10i01.514

- Grade: B+ (controlled measurement)
- Bucket: measurement. The telemetry divergence table quantified: framebuffer pinned at 91.8 percent idle through overload because paged-kv reserves memory at startup; gpu-util saturation compresses the entire health range into 11 points. Engine telemetry — kv occupancy queue depth preemption rate — is the only capacity signal. Validates the never-alert-on-vram operational rule with mechanism.
