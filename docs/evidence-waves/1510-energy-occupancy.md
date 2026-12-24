# Wave: entry 1510 (2026-12-24)

## 1510. output-input energy ratio falls from 115x to 3x as batching rises: rate-card energy assumptions are wrong by an order of magnitude at serving occupancy — measured energy law — https://cs.stanford.edu/~vincewu8/neurips-energy-paper.pdf
- Grade: A- (controlled measurement across two GPUs)
- Bucket: serving-energy. Decode-vs-prefill energy is occupancy-dependent: the output/input energy ratio falls from ~115x at batch 1 to ~3x at batch 64+ because the GPU draws near-full power regardless of utilization. Deployed rate cards assume ~1.5x — wrong by up to two orders of magnitude. Energy accounting without occupancy correction misprices everything.
