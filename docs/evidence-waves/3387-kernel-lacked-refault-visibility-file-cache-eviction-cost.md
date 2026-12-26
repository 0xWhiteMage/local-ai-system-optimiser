# Wave: entry 3387 (2026-12-26)

## 3387. at the time tmo was conceived the kernel lacked any insight into whether file-cache reclamation forced working-set pages to be reloaded: non-resident cache tracking had to be added to measure eviction cost — vendor documentation — https://doi.org/10.1145/3503222.3507731

- Grade: A (upstream kernel work)
- Bucket: linux-memory. The measurement-gap documented: linux reclaimed blind — no visibility into whether evicted pages were actually cold. Psi and refault tracking exist because the kernel could not see its own mistakes. Validates psi-based detection shipped in the doctor: the signals were added precisely because pressure was invisible.
