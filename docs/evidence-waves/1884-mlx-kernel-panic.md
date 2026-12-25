# Wave: entry 1884 (2026-12-25)

## 1884. mlx serving kernel panics with wired memory at 83.5 percent of ram while memoryPressure reports false: the os pressure detection did not fire before the machine died — kv cache unbounded under default wired limit — documented incident — https://github.com/ml-explore/mlx-lm/issues/883
- Grade: A- (documented incident with kernel panic trace)
- Bucket: memory-management. The hardest evidence yet for the macgpu design: a stock mlx server can kernel-panic the entire machine — not a catchable process error, a full reboot — because wired memory is invisible to the pressure detector that is supposed to protect the system. memoryPressure false at 83.5% wired means the os safety signal does not cover the gpu memory class. The kernel panic in IOGPUMemory is the metal driver's own accounting failing. Validates both the wired-limit target and the unbounded-kv advisory.
