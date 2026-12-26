# Wave: entry 4164 (2026-12-26)

## 4164. mmu overhead accounts for up to 16 percent of execution time on scale-out workloads with large pages improving up to 13.9 percent or harming performance depending on memory locality: translation cost and its remedy are both workload-shaped — measurement — https://doi.org/10.1109/iiswc.2014.6983034

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The mmu double-sided evidence quantified: translation overhead is significant but large pages help or harm depending on locality making thp benefit genuinely workload-dependent not universal — hugepages are a tradeoff not a win. Translation cost is real. The fix is conditional.
