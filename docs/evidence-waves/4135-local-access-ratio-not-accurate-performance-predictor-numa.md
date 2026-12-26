# Wave: entry 4135 (2026-12-26)

## 4135. first touch with autonuma is 86 percent slower than interleave without despite higher local access ratio: lar is not an accurate performance predictor on numa systems — measurement — https://www.cs.unb.ca/~sray/papers/ICDE2020_NUMA_Main_Memory_Query.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The lar fallacy documented: optimizing for local access ratio actively harms performance because migration and contention costs exceed locality benefits making the metric itself misleading — numa optimization metrics are wrong. Locality ratio is a vanity metric. Migration cost exceeds locality benefit.
