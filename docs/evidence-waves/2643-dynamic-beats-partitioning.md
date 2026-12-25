# Wave: entry 2643 (2026-12-25)

## 2643. fast core allocation outperforms resource partitioning 11000x for colocated tail latency: microsecond scale interference mitigation beats static isolation — osdi measurement — https://pdos.csail.mit.edu/papers/caladan:osdi20.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: cpu-scheduling. The interference mitigation architecture evidence: dynamic response beats static partitioning by orders of magnitude — but requires custom schedulers beyond linux capability. Stock linux colocation interference is poorly mitigated — more evidence for dedicating inference hosts rather than tuning sharing.
