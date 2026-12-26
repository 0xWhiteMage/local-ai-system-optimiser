# Wave: entry 3757 (2026-12-26)

## 3757. cross-datacenter prefill bandwidth requirements span an order of magnitude by model architecture: standard models need 2-4 tbps at cluster scale while hybrid architectures need only 170 gbps — measurement — https://arxiv.org/html/2604.15039v2

- Grade: B+ (analytic production-grounded)
- Bucket: serving. The disaggregation bandwidth scaling documented: kv transfer requirements are dominated by model architecture choices not just scale — hybrid attention models reduce bandwidth 10x making geo-distribution feasible where standard architectures cannot leave the cluster. Architecture selection is a networking decision. Disaggregation feasibility is model-dependent.
