# Wave: entry 1411 (2026-12-24)

## 1411. memory clock is a separately lockable dvfs domain with its own inference-performance effect: edge governors need emc state — jetson measurement — https://arxiv.org/html/2606.16106v3
- Grade: A- (controlled manipulation isolating the memory-clock variable)
- Bucket: dvfs. Memory-clock independence demonstrated: with CPU and GPU clocks pinned, manipulating only the memory-controller DVFS domain (EMC) produces distinct inference-performance effects — memory frequency is a first-order performance variable separate from compute clocks. Reinforces why memory-clock locking is prohibited: it's powerful enough to matter, therefore powerful enough to harm.
