# Wave: entry 3630 (2026-12-26)

## 3630. industry data shows only 20 percent of reserved container memory is actually used because operators add safety margins to a single aggregate number hiding what is reclaimable: kubernetes memory is systematically 5x over-provisioned — measurement — https://atlarge-research.com/pdfs/2026-hsarrar-bsc_thesis.pdf

- Grade: B+ (production measurement)
- Bucket: linux-memory. The over-provisioning magnitude documented: the gap exists because memory reporting does not decompose into reclaimable and irreducible — operators provision against a misleading number. Five-fold waste of the most expensive cloud resource. Decomposition-aware limits tighten 9 percent safely with much more available.
