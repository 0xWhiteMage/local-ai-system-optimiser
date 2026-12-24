# Wave: entry 1300 (2026-12-24)

## 1300. static interrupt coalescing outperforms dynamic: 60 percent throughput improvement and 50 percent energy reduction at 64kb messages — network os study — https://cs-web.bu.edu/~jappavoo/Resources/Papers/dong.pdf
- Grade: A- (controlled 340-configuration sweep, 5TB of measurement data)
- Bucket: network-tuning. Interrupt-moderation dynamics measured: static ITR-delay configurations beat Linux's dynamic policies by over 60% throughput at 64KB messages while halving energy — adaptive interrupt moderation misjudges batching opportunities. The rx-usecs semantics matter: 0 disables moderation entirely, 1 enables driver-adaptive, fixed values in between. Networking energy and performance are jointly tunable but dynamic defaults are not optimal.
