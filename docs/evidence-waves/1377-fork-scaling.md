# Wave: entry 1377 (2026-12-24)

## 1377. fork cost scales linearly with memory: 64gb instance costs over 600ms to fork; huge pages cut it 50 fold — on-demand-fork measurement — https://doi.org/10.1145/3447786.3456258
- Grade: A (peer-reviewed controlled measurement)
- Bucket: fork-cow. The fork-scaling trap quantified: fork latency grows linearly with allocated memory (176MB already exceeds 1ms; 64GB costs 600ms+) because page tables copy eagerly — and concurrent forks degrade further. Huge pages cut the cost 50x (1GB forked in 0.17ms) by shrinking page-table volume. Worker-per-request serving architectures pay this per spawn: model residency size is a fork-architecture cost variable.
