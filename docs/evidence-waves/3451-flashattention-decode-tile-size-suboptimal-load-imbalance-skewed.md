# Wave: entry 3451 (2026-12-26)

## 3451. flashattention kernels use suboptimal tile size for decode and degrade under uniform and skewed sequence distributions while load-balanced dynamic scheduling significantly outperforms them — measurement — https://arxiv.org/pdf/2501.01005v2.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The kernel-configuration sensitivity documented: even the canonical attention kernel is misconfigured for decode-shaped work — performance depends on input distribution in ways fixed kernels cannot serve. Yet another replication that kernel-level performance is workload-shaped. Engine internals carry their own tuning surface.
