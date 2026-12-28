# Wave: entry 10294 (2026-12-26)

## 10294. GraspNet-1Billion analysis of 6-DoF grasp detection: candidates are ranked by detector confidence, but confidence is often POORLY ALIGNED with grasp quality — successful candidates sit at low ranks. Learned re-ranking from candidate attributes, shell-stratified geometry and object context improves ordering while keeping detector parameters and candidates unchanged across five frozen detectors. The confidence-quality misalignment means the selection step wastes detector capability: the information to pick correctly is present in the candidate set, but the detector's own scoring cannot order it — a second measurement stage exploiting structure the first stage never uses recovers the loss. Matches the judge-variance and scoring-function evidence: the scalar a system emits for ranking is not necessarily correlated with the quantity the user cares about, and the misalignment is invisible until someone measures it directly. Ranking quality audits should compare emitted scores against ground-truth outcomes before trusting top-k selection. https://arxiv.org/abs/2608.00946

- Grade: A
- Bucket: measurement-validity
