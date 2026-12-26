# Wave: entry 3452 (2026-12-26)

## 3452. autonuma increases page unmapping frequency exactly when memory access is unstable amplifying the noise it causes: disabling it reduces energy consumption about 30 percent in affected workloads — measurement — https://arxiv.org/abs/2607.22275

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The balancing feedback loop documented: instability triggers more scanning which causes more instability — the monitor perturbs the measured in a positive feedback. Migration repeatedly moves shared memory between processors defeating thread-aware allocators. Automatic balancing can be an energy and performance negative not just neutral.
