# Wave: entry 3114 (2026-12-26)

## 3114. cache-unaware physical page allocation is a significant source of performance non-determinism: identical executions vary from memory layout luck — controlled kernel study — https://research.spec.org/icpe_proceedings/2010/p223.pdf

- Grade: A- (peer-reviewed kernel study)
- Bucket: measurement-methodology. The layout-luck mechanism confirmed empirically: which physical pages a process gets affects cache conflict patterns, so the same binary on the same machine varies run to run — some fraction of benchmark noise is allocation lottery, not timing noise. Explains part of irreproducibility: reboots reshuffle the layout. Cache-aware allocation reduces variance, but no mainstream kernel does it by default.
