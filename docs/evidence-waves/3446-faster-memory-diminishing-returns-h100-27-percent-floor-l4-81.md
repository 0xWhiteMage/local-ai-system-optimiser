# Wave: entry 3446 (2026-12-26)

## 3446. batch-1 decode reaches only 27 percent of the analytic memory floor on h100 versus 81 percent on l4 because kernel launch tax dominates as memory gets faster: cuda graphs recover 1.26x on h100 but only 1.03x on l4 — measurement — https://arxiv.org/html/2605.30571

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The bandwidth-scaling inversion documented: faster hbm buys less than proportional speedup because cpu-side launch overhead becomes the binding constraint — memory-dominated is not bandwidth-limited. Explains why decode gains from hardware upgrades disappoint: the bottleneck migrates to software. Launch overhead is a first-order decode variable on fast gpus.
