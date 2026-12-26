# Wave: entry 3577 (2026-12-26)

## 3577. comparing first-touch and interleaving numa policies across application suites shows neither dominates: the best policy varies by application because congestion and locality benefits trade differently — measurement — https://people.ece.ubc.ca/~sasha/papers/asplos284-dashti.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The policy-dominance absence documented: first-touch concentrates load risking congestion while interleave spreads load sacrificing locality — which effect dominates is workload-determined. Numa configuration cannot be correct in advance. Replicates the no-universal-answer pattern at the allocation-policy layer.
