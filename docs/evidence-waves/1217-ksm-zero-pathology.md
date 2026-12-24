# Wave: entry 1217 (2026-12-24)

## 1217. ksm zero-page pathology: use_zero_pages causes 48 percent cpu consumption scanning because the kernel zero page is not anonymous — measured configuration trap — https://mustafaerbay.com.tr/en/blog/technology/run-1-yetmedi-ksm-iki-ayri-evet-ister/
- Grade: B (controlled experiment isolating the mechanism)
- Bucket: ksm. A KSM configuration trap measured: with use_zero_pages=1, ksmd consumed 48% of a core continuously because the kernel zero page is not anonymous — scan passes never deduct those pages from the quota, so every wake-up walks the full 132k-page set. Configuration details, not just enable/disable, determine whether KSM is harmless or pathological.
