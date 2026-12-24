# Wave: entry 1512 (2026-12-24)

## 1512. virtualization tlb overhead is mostly absorbed by modern paging-structure caches: well-tuned large-page applications see minimal two-dimensional-walk degradation — ept analysis — https://doi.org/10.1145/3139645.3139652
- Grade: A (peer-reviewed measurement)
- Bucket: virtualization. The virtualization memory-tax update: two-dimensional page walks theoretically cost 6x more lookups, but modern paging-structure caches absorb most of it — well-tuned applications with large pages see minimal degradation. Another case where the textbook overhead (6x) doesn't survive contact with modern hardware mitigations — measured reality is far better than architectural worst-case.
