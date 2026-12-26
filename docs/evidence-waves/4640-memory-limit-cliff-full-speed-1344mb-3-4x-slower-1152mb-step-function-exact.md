# Wave: entry 4640 (2026-12-26)

## 4640. memory limits produce step-function cliffs with a task running full speed at 1344 mb soft limit but 3.4x slower at 1152 mb because the working set no longer fits forcing re-reads every pass — measurement — https://arxiv.org/abs/2612.33685

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The memory limit cliff exact: performance is flat until the limit crosses working set size then degrades discontinuously making limit-setting exact-arithmetic-critical — cliff in single step. 3.4x from 192mb. No graceful degradation.
