# Wave: entry 2917 (2026-12-26)

## 2917. memory-level parallelism requirements measured: single thread bandwidth saturates at mlp of 10 outstanding misses — hyperthreading adds nothing to the ceiling — little law applied to memory measurement — http://www.scottbeamer.net/pubs/beamer-iiswc2015.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The per-core memory parallelism budget quantified: a core sustains about ten outstanding memory requests — bandwidth equals parallelism divided by latency, so single-thread decode speed is capped by outstanding-miss capacity times cache-line rate. Explains why decode cannot reach package bandwidth from few threads: the memory-level parallelism budget is per-core architectural.
