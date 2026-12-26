# Wave: entry 5318 (2026-12-26)

## 5318. memory pressure in one container does not throttle tcp in a sibling container because throttling is cgroup local making container separation protective — controlled reproduction — https://devops-daily.com/posts/memory-cgroup-tcp-throttle-measured

- Grade: A- (controlled measurement)
- Bucket: cgroup-evidence. The throttle isolation boundary: separating memory heavy work from network serving into different containers prevents the throttle coupling — measured.
