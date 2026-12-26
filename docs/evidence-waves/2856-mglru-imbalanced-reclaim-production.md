# Wave: entry 2856 (2026-12-26)

## 2856. mglru imbalanced reclaim at production scale: generational imbalance corrected by per-memcg active aging — aging costs median 342 microseconds per trigger, negligible versus frame budget — android fleet measurement — sigops — https://acm-stag.literatumonline.com/doi/10.1145/3828523.3857058

- Grade: A (production measurement, peer-reviewed)
- Bucket: linux-memory. Production-scale mglru evidence: the generational design creates reclaim imbalance that production devices hit measurably — and the correction is a cheap per-cgroup aging primitive. Server workloads show the same imbalance pattern. Mglru's benefits are real but its behavior is still being understood in production — kernel memory management remains a moving target that static tuning cannot track.
