# Wave: entry 3896 (2026-12-26)

## 3896. readahead efficiency measures only 2-3 percent — most prefetched pages are never used — while inducing high page cache eviction: speculative io mostly wastes bandwidth and memory — measurement — https://sigbed.seas.upenn.edu/archives/2019-10/paper_2018_12.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The readahead waste quantified: prefetching consumes memory bandwidth and cache capacity for pages that are almost never touched — correct only when access is truly sequential which real workloads often are not. Readahead size tuning is workload-dependent. Speculative io is mostly waste.
