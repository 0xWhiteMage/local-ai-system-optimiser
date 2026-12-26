# Wave: entry 3002 (2026-12-26)

## 3002. eric dumazet: when you run hosts for months memory is fragmented — you never see that on benchmarks unless you force fragmentation — driver design must assume order-0 reality — kernel maintainer documentation — https://lists.openwall.net/netdev/2017/02/14/89

- Grade: A (kernel maintainer statement)
- Bucket: linux-memory. The benchmark-versus-production fragmentation gap stated by the maintainer: fresh-boot benchmarks systematically misrepresent long-running hosts because fragmentation is a time-in-service artifact invisible in testing. Network drivers moved to order-0 pages because high-order allocations fail on real hosts — design for fragmentation rather than hoping against it. Validates uptime-aware posture in memory tuning.
