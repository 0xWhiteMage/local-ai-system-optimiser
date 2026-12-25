# Wave: entry 2067 (2026-12-25)

## 2067. dram soft errors are increasingly multi-bit and worsen with capacity scaling: full-device ecc impractical for gpu memory architectures — hardware analysis — https://dl.acm.org/doi/fullHtml/10.1145/3466752.3480111
- Grade: A (peer-reviewed hardware analysis)
- Bucket: reliability. The physical basis for the reliability trend: gpu memory architecture makes strong ecc expensive, so error rates will grow with capacity — inference reliability gets worse as models need more memory, not better. Long-context serving on huge-memory devices is in the highest-risk regime. Reinforces checkpointing and redundancy as operational requirements, not optional extras.
