# Wave: entry 1305 (2026-12-24)

## 1305. absence of swap does not prevent eviction — it removes the kernels cheapest reclaim option and routes pressure to the oom killer — split-lru mechanics — https://unix.stackexchange.com/questions/88693/why-is-swapappiness-set-to-60-by-default
- Grade: B (kernel-mechanism documentation)
- Bucket: swap. The no-swap misconception corrected: without swap the kernel still evicts pages — it just loses the anonymous-page reclaim option, so memory pressure falls entirely on file caches or terminates in OOM kills. Swap is a reclaim-choice expansion, not a performance tax: the relevant question is which pages the kernel may evict, not whether it evicts.
