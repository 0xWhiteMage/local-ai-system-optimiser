# Wave: entry 1847 (2026-12-25)

## 1847. swap lets builds finish at half the memory limit but the mechanism is arithmetic not magic: memory plus swap approximately doubles the limit, and zram beats nvme at the tightest limits — controlled raspberry pi measurement — https://czerner.cz/posts/2026/10/does-kubernetes-node-swap-pay-off-on-a-raspberry-pi/
- Grade: A- (controlled measurement)
- Bucket: memory-management. Swap's capacity contribution quantified honestly: it is additive capacity with speed-dependent cost, not a performance feature. zram outperforming nvme at the tightest limit because compression avoids io entirely at the margin. The capacity-versus-speed tradeoff in clean numbers: correct for memory-starved workloads, wrong for latency-critical ones — exactly why universal swap advice fails.
