# Wave: entry 2108 (2026-12-25)

## 2108. first-touch nearly doubles runtime versus interleave for some workloads: no policy dominates and effects go beyond remote-access penalty — cacm analysis — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/
- Grade: A (peer-reviewed cross-workload analysis)
- Bucket: numa. The policy-inversion catalogued: streaming workloads want interleave because bandwidth aggregation beats latency locality — first-touch concentrates all bandwidth demand on one node's controllers. Numa effects include bandwidth distribution not just latency. The streamcluster 2x penalty demonstrates that default policy can be catastrophic for bandwidth-hungry workloads — inference is exactly that shape on multi-socket.
