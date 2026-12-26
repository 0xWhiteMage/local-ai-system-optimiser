# Wave: entry 5010 (2026-12-26)

## 5010. enabling rdma on four dgx spark nodes yields 2.5x speedup from 8.2 to 25 tokens per second making fabric configuration the difference between useless and usable multi-node — measurement — https://forums.developer.nvidia.com/

- Grade: C+ (user measurement, NVIDIA forums)
- Bucket: gb10. The rdma binary: without proper rdma configuration multi-node inference is non-functional making fabric setup the first-order multi-node task — binary enablement. validated.
