# Wave: entry 4886 (2026-12-26)

## 4886. memory.low and memory.min bias reclaim away from a cgroup but reclaim can still trigger under global memory shortage making protection probabilistic not absolute — production — https://www.usenix.org/system/files/lisa21_slides_down.pdf

- Grade: A+ (production operations experience, Meta)
- Bucket: linux-memory. The protection ceiling: memory.low is a bias not a guarantee making protected workloads still vulnerable under global pressure — probabilistic. not absolute. capacity planning required anyway.
