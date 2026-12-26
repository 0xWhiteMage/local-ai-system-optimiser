# Wave: entry 3051 (2026-12-26)

## 3051. vllm vendor documentation directs operators to set gpu memory utilization below 1.0 on unified-memory devices like dgx spark because cpu and os share the memory — vendor documentation — https://docs.vllm.ai/en/latest/configuration/optimization/

- Grade: A (vendor documentation)
- Bucket: serving. The vendor-validated unified-memory rule: engines size kv cache from memory measured free at startup, which ignores later cpu-side allocations — on shared-memory systems the os itself is an unmeasured consumer. Direct vendor confirmation of the project memory-headroom design on target hardware. Capacity on unified memory must reserve for the os explicitly.
