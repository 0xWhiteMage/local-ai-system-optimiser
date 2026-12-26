# Wave: entry 5392 (2026-12-26)

## 5392. mlx inference kernel panics the entire machine during large context prefill at 173 thousand tokens because metal memory allocation hits an iogpu driver bug making long context on unified memory a stability risk — reproducible bug report — https://github.com/ml-explore/mlx/issues/3186

- Grade: B (reproducible bug report)
- Bucket: macgpu-evidence. The unified memory stability ceiling: large prefill can panic the whole system not just the process making headroom and context limits safety critical on mac — reproduced.
