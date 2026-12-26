# Wave: entry 4930 (2026-12-26)

## 4930. single kernels streaming small buffers achieve only 42 gb per second at 256kb versus 244 at 2gb making kernel launch overhead dominant for small working sets — measurement — https://github.com/jaedync/crucible-strix-halo/blob/main/docs/CALIBRATION.md

- Grade: B+ (controlled measurement)
- Bucket: amd-linux. The small-transfer inefficiency: kernel fixed cost of 5.5us dominates small transfers making per-step bandwidth far below peak for small matrices — launch tax. decode-relevant.
