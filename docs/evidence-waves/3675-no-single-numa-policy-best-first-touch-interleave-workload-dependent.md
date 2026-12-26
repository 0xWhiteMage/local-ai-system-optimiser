# Wave: entry 3675 (2026-12-26)

## 3675. no single numa allocation policy is best across applications with first-touch nearly doubling runtime for streamcluster while helping others: policy choice is workload-shaped by construction — measurement — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The policy-no-winner result from the canonical reference: first-touch maximizes local accesses but fails when threads share data across nodes while interleaving balances allocation without balancing access — each policy embodies a different assumption about sharing. Numa configuration cannot be universal. Validates the read-only numa posture.
