# Wave: entry 4451 (2026-12-26)

## 4451. pagedattention wastes up to 79.6 percent of memory on heterogeneous models because it allocates kv cache uniformly across layers ignoring architectural differences — measurement — https://dl.acm.org/doi/10.1145/3731569.3764823

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The architecture-aware waste documented: uniform allocation breaks on hybrid architectures making engine memory management model-architecture-dependent — uniform allocation wastes. Heterogeneity breaks. Architecture matters.
