# Wave: entry 2542 (2026-12-25)

## 2542. attention layers differ in cache requirements by dispersion and temporal shift: uniform allocation measurably inefficient — iclr analysis — https://proceedings.iclr.cc/paper_files/paper/2025/hash/dfae940651f3e690a12e19c874edad7c-Abstract-Conference.html
- Grade: A- (peer-reviewed analysis)
- Bucket: inference-architecture. The layer-heterogeneity mechanism: attention dispersion and shift dynamics vary across layers, models, and contexts — layers need different cache sizes and uniform allocation wastes memory on some layers while starving others. Validates heterogeneous-allocation approaches but confirms configuration is model-dependent — the no-universal-configuration evidence inside the model itself.
