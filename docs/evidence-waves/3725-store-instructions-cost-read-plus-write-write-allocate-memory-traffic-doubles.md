# Wave: entry 3725 (2026-12-26)

## 3725. write-allocate cache policy means every store instruction generates one read plus one write to memory: pure-write workloads actually produce 50-50 mixed traffic doubling expected memory cost — measurement — https://arxiv.org/abs/2405.10170

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The write-allocate traffic amplification documented: memory traffic calculations assuming writes cost writes underestimate by 2x because the cache line must be read first — bandwidth accounting requires knowing the cache policy. Memory-system behavior contradicts naive mental models. Traffic composition matters as much as volume.
