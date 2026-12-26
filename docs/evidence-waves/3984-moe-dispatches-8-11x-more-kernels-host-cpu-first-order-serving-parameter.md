# Wave: entry 3984 (2026-12-26)

## 3984. moe models dispatch 8-11x more kernels per output token than dense models making host cpu single-thread performance a first-order serving parameter: faster cpus cut orchestration overhead 10-29 percent — measurement — https://arxiv.org/html/2603.12465v1

- Grade: A- (controlled measurement)
- Bucket: serving. The host-bound serving regime quantified: for moe workloads the orchestration tax dominates and cpu quality matters more than marginal gpu improvements — provisioning moe serving is partly a cpu procurement decision. Host dispatch is a first-order cost center. Cpu upgrades are serving upgrades for moe.
