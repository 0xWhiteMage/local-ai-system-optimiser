# Wave: entry 4849 (2026-12-26)

## 4849. mglru aging gates keep cold anonymous pages of backgrounded applications outside reclaimable generations forcing reclaim onto recently-used file pages causing the memavailable regression — production analysis — https://doi.org/10.1145/3828523.3857058

- Grade: A (production fleet analysis)
- Bucket: linux-memory. The mglru mechanism exact: the aging gate structurally misclassifies cold anon as inaccessible making file cache the victim of an anon-memory problem — inversion mechanism. gate artifact. upstream-confirmed.
