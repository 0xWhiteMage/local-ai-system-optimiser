# Wave: entry 4221 (2026-12-26)

## 4221. cuda memory pools are overprovisioned on gb10 and fragmentation further reduces memory capacity: memory pool behavior degrades effective memory capacity making actual usable memory less than physical — measurement — https://arxiv.org/abs/2606.11916

- Grade: A- (controlled measurement)
- Bucket: serving. The memory pool overprovisioning documented: cuda memory pools consume more memory than needed while fragmentation prevents using what remains making effective capacity significantly below physical — memory capacity is degraded. Pools hoard. Fragmentation shrinks.
