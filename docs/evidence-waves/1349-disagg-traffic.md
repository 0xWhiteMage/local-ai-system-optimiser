# Wave: entry 1349 (2026-12-24)

## 1349. disaggregation benefits are traffic-pattern dependent: most effective for prefill-heavy workloads and larger models — hundreds of thousands of design points evaluated — systematic study — https://arxiv.org/html/2506.05508
- Grade: A (first systematic study at scale, hundreds of thousands of design points)
- Bucket: disaggregation. Disaggregation's value is conditional, quantified at scale: it helps most under prefill-heavy traffic where coupled serving forces prefill-decode interference, and for larger models — and requires dynamic rate matching plus elastic scaling to reach the Pareto frontier. Under decode-heavy traffic co-located piggybacking wins instead. The architecture decision is workload-dependent: corroborating the disaggregation-inverts-by-traffic finding with systematic breadth.
