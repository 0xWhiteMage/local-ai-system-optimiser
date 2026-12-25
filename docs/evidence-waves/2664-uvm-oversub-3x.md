# Wave: entry 2664 (2026-12-25)

## 2664. uvm oversubscription triples batch processing time: eviction dominates all other costs, host memory hardcoded as eviction destination making gpu gpu migration span three locations — taco measurement — https://dl.acm.org/doi/10.1145/3632953
- Grade: A (peer-reviewed measurement)
- Bucket: gpu-memory. The unified memory oversubscription penalty mechanized: once gpu memory fills, eviction costs dominate everything — and the hardcoded host relay means gpu to gpu migration physically traverses host memory. Interconnect advantages vanish under oversubscription because eviction cost is uniform. Memory capacity planning is more important than interconnect topology for multi gpu uvm — strong validation of the capacity first posture.
