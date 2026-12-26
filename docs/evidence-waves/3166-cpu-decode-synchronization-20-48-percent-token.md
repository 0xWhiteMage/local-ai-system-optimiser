# Wave: entry 3166 (2026-12-26)

## 3166. even with node-local weight placement threads spend 20-48 percent of each token waiting at synchronization points in multi-numa cpu decode: placement is necessary but not sufficient — measurement — https://arxiv.org/abs/2610.28620

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The cpu-decode synchronization tax quantified: the wait is mostly for the slowest threads of each node — barrier structure not bandwidth bounds multi-socket decode. Explains why cpu inference scales sublinearly even with perfect memory placement: decode is a tightly-coupled parallel workload with straggler-dominated steps. Replicates the synchronization-tax pattern in a third domain.
