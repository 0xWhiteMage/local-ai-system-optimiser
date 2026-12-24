# Wave: entry 1539 (2026-12-24)

## 1539. gpu sharing mechanisms cost inference tail latency 189-345 percent above isolation: kernel-level priority scheduling fails to mitigate co-execution interference — tally comparison — https://arxiv.org/html/2410.07381v2
- Grade: A- (systematic controlled comparison)
- Bucket: gpu-sharing. GPU-sharing latency is brutal with commodity mechanisms: time-slicing +252%, MPS +345%, even priority-aware kernel-level scheduling +189-196% tail-latency inflation versus isolated execution. Only block-level scheduling holds it to 7.2%. Sharing a GPU between inference and anything else is a tail-latency decision, not a utilization freebie — co-execution interference survives kernel-level prioritization.
