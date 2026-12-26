# Wave: entry 3659 (2026-12-26)

## 3659. hugepage benefits appear larger in energy than performance with 20 percent runtime reduction translating to 27 percent energy reduction because translation work consumes power even when off critical path — measurement — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The energy-performance asymmetry documented: tlb misses cost energy whether or not they cost time because page walks burn power — hugepage evaluation measuring only performance underestimates total benefit. Energy optimization and latency optimization have different hugepage thresholds. Benefit assessment is metric-dependent.
