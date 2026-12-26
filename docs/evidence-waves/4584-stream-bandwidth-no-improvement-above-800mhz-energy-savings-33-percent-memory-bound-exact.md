# Wave: entry 4584 (2026-12-26)

## 4584. memory-intensive stream bandwidth does not improve above 800mhz gpu core frequency while power drops linearly with frequency yielding 33 percent energy savings at the optimal point making core frequency irrelevant for memory-bound work — measurement — https://doi.org/10.1016/j.future.2023.07.011

- Grade: A- (peer-reviewed measurement, GA100/GV100/MI210)
- Bucket: gpu-power. The memory-bound frequency-insensitivity root cause: core clocks do not drive hbm so memory-bound kernels gain nothing from frequency above the saturation point — bandwidth flat above 800mhz. 33 percent savings. Core frequency irrelevant.
