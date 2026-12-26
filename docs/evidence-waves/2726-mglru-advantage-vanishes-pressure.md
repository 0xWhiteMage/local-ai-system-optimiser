# Wave: entry 2726 (2026-12-26)

## 2726. mglru versus 2qlru performance differences diminish under high memory constraint: only 1.6 percent average advantage across benchmarks — sc workshop measurement — https://dl.acm.org/doi/10.1145/3731599.3767537

- Grade: B+ (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-policy answer is itself pressure-dependent: mglru's advantages are real at moderate pressure but nearly vanish exactly when memory is tightest — the regime where reclaim policy should matter most. Kernel memory management improvements benchmark at operating points away from where the pain is. Another replication of operating-point dependence: even the question of which reclaim algorithm is better has no pressure-independent answer.
