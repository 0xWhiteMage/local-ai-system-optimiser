# Wave: entry 3854 (2026-12-26)

## 3854. container memory management faces a structural dilemma: without limits there is no performance isolation but with limits memory cannot consolidate to the active container — measurement — https://perso.lip6.fr/Marc.Shapiro/papers/2019/Highlighting%20the%20Container%20Memory%20Consolidation%20Problems%20in%20Linux%20Laniel-NCA-2019.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The isolation-consolidation tradeoff formalized: memory limits protect neighbors but strand idle memory in inactive containers — the correct limit is dynamic not static because demand fluctuates. Static memory configuration is wrong whenever workloads vary. Container memory management is a control problem not a configuration problem.
