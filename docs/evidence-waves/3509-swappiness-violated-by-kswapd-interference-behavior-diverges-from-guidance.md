# Wave: entry 3509 (2026-12-26)

## 3509. kswapd behavior seriously violates the guidance of swappiness due to external interference: the canonical knob does not control the mechanism it nominally owns even in the legacy lru — measurement — https://doi.org/10.1145/3607937

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The swappiness disconnect replicated in the legacy path: the scan-ratio arithmetic is overridden by interference effects so observed reclaim diverges from configured preference — the knob failure predates mglru. Kernel memory-balancing behavior is emergent not parameter-driven. Tuning swappiness adjusts intent not outcome.
