# Wave: entry 3147 (2026-12-26)

## 3147. gpu memory oversubscription through unified memory shows cliff behavior: execution time stays flat then increases suddenly and dramatically at an application-specific ratio — measurement — https://research.spec.org/icpe_proceedings/2022/proceedings/p67.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-memory. The oversubscription hazard quantified: uvm does not degrade gracefully — the eviction machinery converts linear memory growth into nonlinear time collapse. Capacity planning must respect the cliff, not the average. Another replication of the nonlinear-cliff pattern: memory hierarchies fail suddenly, not gradually, validating headroom-first design.
