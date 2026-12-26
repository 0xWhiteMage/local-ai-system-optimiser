# Wave: entry 4176 (2026-12-26)

## 4176. multi-token prediction raises single-user speed 15-88 percent but lowers throughput under load on fixed-length workloads: speculative decoding benefit is workload-dependent even within one engine — measurement — https://arxiv.org/abs/2612.17856

- Grade: A- (controlled measurement)
- Bucket: serving. The speculation workload inversion documented: speculative decoding helps interactive single-user but harms batch throughput making sd benefit depend on serving mode not just acceptance rate — speculation is mode-dependent. Interactive wins batch loses. Same engine opposite outcomes.
