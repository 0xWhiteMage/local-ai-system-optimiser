# Wave: entry 1439 (2026-12-24)

## 1439. gpu inference is nearly os-neutral: ubuntu versus windows single-stream decode within 0-3.4 percent on identical hardware — controlled comparison — https://www.ico.de/img-79/pdf/ybto106/Ubuntu%20Windows%20LLM%20Benchmark%20mit%20AMD%20Threadripper.pdf
- Grade: B+ (controlled same-hardware comparison, extensive sweep)
- Bucket: os-comparison. OS neutrality for GPU-bound inference measured: identical Threadripper/RTX-5090 hardware produces single-stream decode within 0-3.4% across Ubuntu and Windows — when the GPU does the work, the host OS mostly disappears. OS-level tuning matters where the OS touches the workload: memory management, scheduling, and IO paths, not the GPU compute itself.
