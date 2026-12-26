# Wave: entry 3596 (2026-12-26)

## 3596. swap readahead helps spatially local workloads like pagerank but hurts random-access ones: io requests rise 3.4x without readahead yet some workloads perform better without it — measurement — https://doi.org/10.1145/3631882.3631884

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The swap-readahead tradeoff quantified: fixed 8-page readahead is a bet on sequentiality that loses for random access — wasted io amplifies memory pressure exactly when memory is scarce. Readahead correctness is workload-access-pattern-dependent. Validates kernel developers noting random workloads need different treatment.
