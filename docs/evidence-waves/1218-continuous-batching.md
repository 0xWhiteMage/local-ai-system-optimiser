# Wave: entry 1218 (2026-12-24)

## 1218. continuous batching measured at 8-23x throughput over naive batching — anyscale reproduction of orca iteration-level scheduling — https://www.anyscale.com/blog/continuous-batching-llm-inference
- Grade: B+ (controlled same-workload comparison across three serving stacks)
- Bucket: batching-magnitude. Iteration-level scheduling measured: 8x throughput over naive batching in continuous-batching implementations, up to 23x with continuous-batching-specific memory optimizations. The scheduling magnitude hierarchy for serving: batching strategy dominates most other tunables — engine-owned but essential context for sizing the OS-level contribution.
