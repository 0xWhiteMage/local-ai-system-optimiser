# Wave: entry 2225 (2026-12-25)

## 2225. single-socket tcp processing saturates one cpu core at 9.88gbps: half the cycles in tcp/ip and netdevice processing — scaling requires multiple sockets — stack measurement — https://www.qizhecai.com/papers/netchannel.pdf
- Grade: A- (cpu-breakdown measurement)
- Bucket: networking. The network-stack cpu ceiling quantified: single connections bottleneck on one core regardless of core count. io_uring doesn't help — syscall overhead isn't the cost, the stack processing itself is. Inference serving pipelines must parallelize across connections; per-connection bandwidth has a cpu-bound ceiling independent of nic capability.
