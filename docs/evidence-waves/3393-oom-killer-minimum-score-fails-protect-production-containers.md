# Wave: entry 3393 (2026-12-26)

## 3393. production containers are mistakenly killed by the linux oom killer even with minimum oom score because ranking weighs memory footprint alongside the score: the protection mechanism does not protect — vendor measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (peer-reviewed production measurement)
- Bucket: linux-memory. The oom-score protection failure documented: negative scores only bias not exclude — large memory consumers remain targets regardless of operator intent. Inference servers are structurally the largest consumers hence structurally the victims. The only reliable protection is eliminating the pressure itself.
