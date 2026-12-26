# Wave: entry 4978 (2026-12-26)

## 4978. io-wait boosting jumps frequency to maximum when tasks wake from io then decays back making storage-heavy workloads frequency-inflated regardless of compute need — kernel documentation — https://docs.kernel.org/7.0/admin-guide/pm/cpufreq.html

- Grade: A (kernel documentation)
- Bucket: linux-power. The io boost side effect: io-heavy inference phases inflate frequency without compute justification making governor behavior workload-confounded — heuristic pileup. documented.
