# Wave: entry 2799 (2026-12-26)

## 2799. unicache unifies prefix cache eviction across heterogeneous workloads: hit ratio measured across cache budget sweep 0.5-0.9 of free gpu memory — workload mixture changes optimal eviction — acm measurement — https://dl.acm.org/doi/pdf/10.1145/3805652

- Grade: B+ (peer-reviewed measurement)
- Bucket: kv-cache. Eviction optimality is workload-mixture-dependent: the same cache budget performs differently across trace mixes, and the winning policy adapts to heterogeneity rather than optimizing one workload class. Cache management joins the evidence pattern — policy correctness is a function of what you are serving, measured on production traces not synthetic benchmarks.
