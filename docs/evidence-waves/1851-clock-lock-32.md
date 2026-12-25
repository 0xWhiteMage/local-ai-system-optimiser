# Wave: entry 1851 (2026-12-25)

## 1851. clock locking recovers up to 32 percent of decode energy at minimal throughput loss while power caps do nothing for decode — phase-aware energy characterization across four attention architectures — h200 measurement — https://arxiv.org/html/2605.11999
- Grade: A (systematic controlled measurement)
- Bucket: gpu-power. The cap-versus-lock comparison now formalized on datacenter hardware: capping is illusory for decode because the gpu idles between kernel launches below half its rating, while clock locking directly removes the power. The gb10 operator knee measurements and the h200 formal characterization converge: frequency ceiling is the decode energy lever, power caps are a prefill-only instrument. Three architecture-dependent frequency-scaling classes mean the magnitude is model-architecture-dependent — recurrent architectures behave differently again.
