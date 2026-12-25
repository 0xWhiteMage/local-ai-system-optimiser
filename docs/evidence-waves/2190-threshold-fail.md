# Wave: entry 2190 (2026-12-25)

## 2190. static hot-page thresholds fail across workloads: no single threshold classifies correctly — hot set sizes vary dynamically beyond fast-tier capacity — memtis analysis — https://dl.acm.org/doi/10.1145/3600006.3613167
- Grade: A (peer-reviewed analysis)
- Bucket: memory-management. The tiering-threshold problem generalized: fixed hot/cold classification is wrong somewhere always because hot set size is workload-dynamic. When hot data exceeds fast memory, arbitrary subsets get cached — the worst possible outcome. Memory hierarchy management cannot be statically configured correctly; it requires continuous measurement-based adaptation, which itself costs.
