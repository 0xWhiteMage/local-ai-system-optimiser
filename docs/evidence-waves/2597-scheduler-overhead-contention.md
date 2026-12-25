# Wave: entry 2597 (2026-12-25)

## 2597. io scheduler cgroup interaction costs up to 18.87 percent latency with bfq and mq deadline even without contention: iiswc measurement — https://atlarge-research.com/pdfs/2025-iiswc-cgroups.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: storage-io. Scheduler overhead measurable even without contention: the fairness machinery costs latency when there is nothing to be fair about. Container io control amplifies scheduler cost — stacking control layers compounds overhead. Evidence for minimalism in io configuration on single workload inference hosts.
