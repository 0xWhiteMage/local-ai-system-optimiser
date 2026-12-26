# Wave: entry 2961 (2026-12-26)

## 2961. eager mode costs about 30ms per forward pass on dgx spark serving with cuda graphs reducing overhead 29 to 9ms: launch overhead dominates small models on unified memory — operator measurement — https://github.com/JacobWillson13/dgx-spark-cluster

- Grade: B+ (controlled operator measurement)
- Bucket: gb10. The cuda-graph magnitude on target hardware: eager-mode launch tax is a third of decode step time at typical sizes — compilation matters more than most system tuning for decode. Confirms the mechanism evidence that cuda graphs help exactly where launch tax dominates: small fast kernels on unified memory. Engine configuration exceeds os tuning as the decode lever, again.
