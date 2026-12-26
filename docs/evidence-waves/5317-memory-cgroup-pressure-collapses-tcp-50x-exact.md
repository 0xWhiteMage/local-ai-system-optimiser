# Wave: entry 5317 (2026-12-26)

## 5317. memory pressure inside a cgroup throttles tcp throughput from 13.9 to 0.28 megabytes per second a 50x collapse because socket buffers cannot reclaim making memory limited serving containers lose network — controlled reproduction — https://devops-daily.com/posts/memory-cgroup-tcp-throttle-measured

- Grade: A- (controlled measurement, reproduced across kernels)
- Bucket: cgroup-evidence. The memory network coupling: memory pressure silently throttles network making memory limits dangerous for serving containers — measured replicated.
