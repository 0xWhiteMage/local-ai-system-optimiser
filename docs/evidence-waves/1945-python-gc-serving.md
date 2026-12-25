# Wave: entry 1945 (2026-12-25)

## 1945. python cyclic gc is the largest cpu cost in a serving worker: 36-50 percent of wall time saturated, full collections stall every stream 190ms every 3s — freeze plus raised thresholds lifts the throughput ceiling 35 percent — vllm production measurement — https://github.com/ai-dynamo/dynamo/pull/19205
- Grade: A (controlled production measurement, multiple configurations)
- Bucket: python-runtime. The python tax on serving quantified: gc is not noise, it is the single largest cpu consumer in a saturated inference worker — and it stalls all streams simultaneously. gc.freeze after init plus raised thresholds is being adopted across vllm/dynamo/sglang as a result. Engine-level fix but os-relevant: anything forcing allocations in the serving process feeds the collector. Python's runtime is a first-order serving performance variable invisible to system monitoring.
