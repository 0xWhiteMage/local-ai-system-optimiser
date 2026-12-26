# Wave: entry 5623 (2026-12-26)

## 5623. pytorch stable abi string unboxing leaks 48 bytes per call in hot paths growing vllm host memory half a gigabyte per hour under continuous load making long running engines oom independent of gpu memory management — vendor upstream bug documented — https://github.com/vllm-project/vllm/issues/50150

- Grade: A (vendor documented bug)
- Bucket: engine-evidence. The silent host leak: long serving runs leak host memory through framework abi bugs making host memory headroom a serving stability requirement — vendor documented.
