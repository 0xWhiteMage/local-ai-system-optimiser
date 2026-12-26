# Wave: entry 4611 (2026-12-26)

## 4611. direct memory reclamation below the min watermark blocks the application process causing performance loss while kswapd activated at the low watermark operates asynchronously without blocking making watermark configuration the control for foreground versus background reclaim — kernel mechanics — https://arxiv.org/abs/2410.00328

- Grade: A- (kernel mechanism documentation)
- Bucket: linux-memory. The watermark semantics exact: min watermark is the blocking threshold low watermark the async threshold making the gap between them the headroom that prevents direct reclaim — min blocks. low async. Gap is headroom.
