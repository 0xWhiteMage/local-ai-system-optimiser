# Wave: entry 1938 (2026-12-25)

## 1938. ec2 network tail latencies are instance-placement dependent: bad neighbors degrading 99.9th percentile rtts detectable and avoidable — five-week measurement — bobtail study — https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final77.pdf
- Grade: A- (production cloud measurement)
- Bucket: interference. Even network latency in the cloud is a noisy-neighbor lottery: tail degradation correlates with placement and persists per instance. The mitigation measured — detect and re-instantiate away from bad neighbors — is a deployment strategy not an os tuning. Implication for benchmarking in cloud environments: the instance you draw is a confound; replicate across instances or acknowledge the lottery.
