# Wave: entry 1313 (2026-12-24)

## 1313. hbm thermal throttling mechanism is refresh-rate doubling: bandwidth -27 percent read latency +70 and refresh energy +400 past trip points — thermal co-optimization study — https://nanocad.ee.ucla.edu/wp-content/papercite-data/pdf/j84.pdf
- Grade: A (peer-reviewed, DRAMSim3-quantified mechanism analysis)
- Bucket: thermal. HBM throttling is not just clock reduction: DRAM capacitor leakage increases with temperature, forcing JEDEC-mandated refresh-rate doubling past trip points (85/95C) — costing 27% bandwidth, +70% read latency and 4x refresh energy. Memory-bound inference hits a compounding thermal wall: the memory itself degrades independent of compute throttling. Decode, being bandwidth-bound, is the most exposed workload class.
