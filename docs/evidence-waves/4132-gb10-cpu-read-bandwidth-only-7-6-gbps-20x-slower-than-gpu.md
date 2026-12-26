# Wave: entry 4132 (2026-12-26)

## 4132. gb10 cpu memory read bandwidth is only 7.62 gb/s versus gpu 161 gb/s: host cpu memory access is 20x slower than gpu making cpu-side memory operations a bottleneck by design — measurement — https://github.com/parallelArchitect/gb10-uma-diagnostics

- Grade: B+ (community reproducible measurement)
- Bucket: dgx. The cpu bandwidth deficit measured on gb10: cpu reads are over 20x slower than gpu reads making any cpu-side data processing inherently bottlenecked — unified memory is asymmetric. Cpu memory access is the weak path. Host-side operations are bandwidth-starved.
