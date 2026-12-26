# Wave: entry 3068 (2026-12-26)

## 3068. prefill-decode disaggregation with instance recycling reduces ttft 44 percent and completion time 40 percent without doubling resource cost: the static-disaggregation cost intuition is wrong when instances can flip — measurement — https://acm-stag.literatumonline.com/doi/full/10.1145/3732941

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The disaggregation economics refined: the benefit depends on workload mix (heavy-light ratios) and the cost depends on scheduling flexibility — static disaggregation wastes resources but dynamic flipping recovers them. Replicates the workload-shape dependency: mixed workloads are where disaggregation pays, uniform ones are where it costs. Serving architecture is a workload-mix decision.
