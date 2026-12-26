# Wave: entry 3818 (2026-12-26)

## 3818. mglru makes better reclamation decisions than traditional lru at higher decision cost with benefits diminishing under severe memory constraint: the advantage is pressure-dependent — measurement — https://doi.org/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mglru tradeoff formalized at sc25: reclamation quality improves but the mechanism costs more cpu and the advantage shrinks exactly when memory is scarcest — mglru also exhibits high performance variance across identical executions. Page replacement policy is pressure-regime-dependent. No eviction policy is uniformly best.
