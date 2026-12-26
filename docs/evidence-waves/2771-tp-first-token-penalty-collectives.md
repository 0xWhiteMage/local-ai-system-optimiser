# Wave: entry 2771 (2026-12-26)

## 2771. tensor parallelism pays 2-4x first-token penalty against pipeline even on fast fabric: per-token collectives not bandwidth dominate — asymmetric memory-ratio pipeline split wins up to 17 percent — heterogeneous cluster measurement — https://dl.acm.org/doi/pdf/10.1145/3820355.3820384

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The mechanism isolation: tp's penalty is synchronization-per-token, not bytes — so faster fabric does not fix it, contradicting the intuition that better networks rescue tensor parallelism. Pipeline parallelism ships one activation per stage transition versus collectives every layer. No engine wins overall — the correct parallelism mode is engine-and-operating-point-dependent even on identical hardware.
