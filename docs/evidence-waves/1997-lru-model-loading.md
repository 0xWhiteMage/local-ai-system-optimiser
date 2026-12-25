# Wave: entry 1997 (2026-12-25)

## 1997. kernel lru page cache cannot detect model-loading temporal locality: 38 percent slower loads when cache is constrained to 45 percent of model size — eviction overhead on critical path — fast26 measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: storage-io. The mechanism behind the programmable-page-cache evidence: the kernel's popularity-sampling lru structurally cannot tell when a model page has been consumed by the gpu and become dead — so it keeps dead pages and evicts live ones under pressure. Model loading is a workload where the kernel's generic policy is provably wrong. Supports the readahead/directio loading-path evidence with the mechanism: host page cache for model weights is mostly waste after first load.
