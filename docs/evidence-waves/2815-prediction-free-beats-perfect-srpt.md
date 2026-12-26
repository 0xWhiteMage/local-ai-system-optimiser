# Wave: entry 2815 (2026-12-26)

## 2815. prediction-free tail-aware scheduling reduces p99 latency 35-50 percent relative to srpt with perfect length knowledge: prediction-driven policies fragile under distribution shift — production trace evaluation — https://proceedings.mlr.press/v306/li26n.html

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The strongest scheduling inversion yet: a policy using no length predictions beats one using perfect length knowledge — because brittleness under shift costs more than information gains. Robustness dominates information in serving scheduling. Deep implication: the entire decode-length-prediction literature optimizes the wrong axis — distribution-robust simple signals beat accurate fragile predictors.
