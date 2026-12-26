# Wave: entry 2736 (2026-12-26)

## 2736. facebook async production load shedding on memory pressure: rejecting jobs when pressure exceeds threshold decreased memory overflows and increased throughput 25 percent — smaller servers same reliability — vendor documentation — https://facebookmicrosites.github.io/cgroup2/docs/memory-strategies.html

- Grade: A (vendor production documentation)
- Bucket: linux-memory. The positive-side psi evidence: pressure stall information is not just a failure detector but a capacity-management signal — shedding load at the pressure onset improved throughput 25 percent because avoiding collapse is worth more than accepting marginal work. The mechanism transfers to inference serving: admission control on memory pressure converts collapse-shaped degradation into bounded degradation. Further validation of psi as the operationally correct memory signal — now doctor-visible.
