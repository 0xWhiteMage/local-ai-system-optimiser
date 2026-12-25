# Wave: entry 2196 (2026-12-25)

## 2196. cstate wake-up latencies measured: skylake baseline 235 microseconds versus haswell 3 microseconds for the same operation — microarchitecture transitions worsened across generations — measurement — https://doi.org/10.1145/3632366.3632385
- Grade: A- (controlled measurement)
- Bucket: cpu-power. The idle-state cost quantified per generation: wake-up latency grew worse in newer microarchitectures — deep cstates on modern cores cost tens to hundreds of microseconds per wake. Inference's bursty cpu activity hits this repeatedly: every gpu-wait idle gap followed by a wake. The first cstates capture most of the power savings (c1/c1e drop to 4-16 percent) — deep states buy little extra power but cost real latency.
