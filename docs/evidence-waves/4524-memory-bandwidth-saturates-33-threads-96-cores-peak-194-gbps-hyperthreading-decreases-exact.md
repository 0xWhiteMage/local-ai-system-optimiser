# Wave: entry 4524 (2026-12-26)

## 4524. memory bandwidth saturates at 33 threads out of 96 cores reaching peak 194 gb/s then decreases with hyperthreading making underpopulation optimal for memory-bound work — measurement — https://doi.org/10.15781/t2v40kf40

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The bandwidth saturation exact: peak bandwidth needs only one-third of cores making thread count beyond saturation pure overhead — bandwidth saturates at 33 threads. Peak then declines. Underpopulation wins.
