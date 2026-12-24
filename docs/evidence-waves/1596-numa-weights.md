# Wave: entry 1596 (2026-12-24)

## 1596. cross-socket memory reads cost 38 percent and interleaving yields only 48-55 percent of local bandwidth: multi-node cpu inference requires per-node weight placement — multi-node decoding measurement — https://arxiv.org/abs/2610.28620
- Grade: A- (systematic measurement)
- Bucket: numa. NUMA cost is quantified for inference: interleaving weights across nodes reaches only half the machine's local bandwidth because every thread reads remote memory half the time. Even llama.cpp's `--numa distribute` achieves only 49% of local bandwidth. Multi-socket CPU inference is bandwidth-partitioned first — weight placement per node is the difference between using the machine and using half of it.
