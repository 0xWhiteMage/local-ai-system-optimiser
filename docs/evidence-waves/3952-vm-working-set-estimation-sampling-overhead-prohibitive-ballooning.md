# Wave: entry 3952 (2026-12-26)

## 3952. estimating vm working sets by trapping memory accesses is prohibitively expensive forcing hypervisors to sample subsets and infer: memory reclamation decisions rest on statistical guesses — measurement — https://files.usenix.org/s3fs-public/cdn/icac13_chiang.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The working-set observability problem: precise memory usage information is too expensive to collect so ballooning and overcommit decisions operate on estimates — memory management at every layer is inference not measurement. Observability cost shapes memory policy. Working set size is fundamentally estimated.
