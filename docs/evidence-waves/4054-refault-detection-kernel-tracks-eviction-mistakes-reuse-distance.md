# Wave: entry 4054 (2026-12-26)

## 4054. the kernel tracks refaults through reuse distance measurement: refaults occurring within resident memory size prove the eviction was a mistake making refault rate the correctness signal for reclaim — measurement — https://tangchq74.github.io/TMO-ASPLOS22.pdf

- Grade: A+ (asplos peer-reviewed)
- Bucket: linux-memory. The eviction correctness mechanism documented: the kernel can measure its own mistakes because refaulting pages prove they were evicted wrongly — reclaim tuning has an observable error signal enabling feedback control. Memory management quality is measurable. Refaults are eviction regret.
