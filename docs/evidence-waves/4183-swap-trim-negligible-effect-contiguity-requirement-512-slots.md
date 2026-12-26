# Wave: entry 4183 (2026-12-26)

## 4183. swap trim has negligible performance effect because the 512-slot contiguity requirement means most invalidated slots cannot be trimmed: swap ssd degradation is inherent to the interface design — measurement — https://dl.acm.org/doi/full/10.1145/3582434

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The swap trim ineffectiveness documented: the trim mechanism is architecturally unable to help swap because contiguity requirements exclude most invalidations making swap ssd wear and degradation inherent — swap storage management is broken by design. Trim cannot help. Contiguity excludes everything.
