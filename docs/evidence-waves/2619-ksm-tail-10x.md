# Wave: entry 2619 (2026-12-25)

## 2619. ksm tail latency impact up to 5-10.9x on co running applications: cpu based deduplication severe enough that hyperscalers offload to accelerators — atc measurement — https://www.usenix.org/system/files/atc25-ji.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The ksm harm magnitude final form: not just 3.3x average degradation but 5-11x tail latency — the scanning cpu cost lands exactly where latency sensitive work lives. Hyperscalers deploy hardware accelerators specifically to escape the cpu cost. The doctor's ksm detection is validated at the strongest tier — this is not a marginal effect.
