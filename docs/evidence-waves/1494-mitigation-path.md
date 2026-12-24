# Wave: entry 1494 (2026-12-24)

## 1494. spectre meltdown mitigation overheads are workload-path-specific: syscall-heavy and io-heavy workloads pay the kpti cost while compute-bound barely notice — eurosec measurement — https://www4.cs.fau.de/Publications/2021/herzog_2021_eurosec.pdf
- Grade: A- (peer-reviewed controlled measurement)
- Bucket: measurement. Mitigation costs are path-dependent: KPTI and speculation controls tax syscall and context-switch-heavy paths heavily while compute-bound workloads barely notice. Inference serving sits in the compute-heavy regime for decode but the syscall-heavy regime for token streaming and networking — mitigation overhead lands on the serving path not the matrix math.
