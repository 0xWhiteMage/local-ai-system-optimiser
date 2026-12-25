# Wave: entry 2318 (2026-12-25)

## 2318. cuda async allocator hostage crisis: sparse surviving allocations pin entire superblocks — oom with minimal visible allocation — mechanism measurement — https://doi.org/10.1109/ipdpsw71298.2026.00026
- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-inference. The async-allocator fragmentation mechanism formalized: a few surviving small allocations prevent reclaim of large physical blocks — memory usage appears low while allocation capacity is exhausted. Explains mysterious inference-serving ooms where visible memory shouldn't bind. Allocator behavior is a capacity variable invisible to application-level accounting.
