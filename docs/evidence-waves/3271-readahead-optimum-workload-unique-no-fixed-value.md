# Wave: entry 3271 (2026-12-26)

## 3271. each workload requires a different readahead size for optimal performance: the value typically left at its default is workload-unique with no fixed optimum — measurement — https://arxiv.org/abs/2111.11554

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The readahead no-universal result: twenty candidate values across workloads each peak at different points — cache pollution versus re-read cost balance is access-pattern-shaped. Machine learning prediction beats any static value because none exists. Validates the readahead correction already in the project (conservative default is least-harm, not optimal) and confirms no better static value exists.
