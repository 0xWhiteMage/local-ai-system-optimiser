# Wave: entry 4560 (2026-12-26)

## 4560. prefill flops utilization peaks at sequence length 128-256 then declines as sequences grow longer converging to around 42 percent for all batch sizes making prefill efficiency length-dependent — measurement — https://hdl.handle.net/1721.1/151543

- Grade: B+ (controlled measurement, MIT thesis)
- Bucket: serving. The prefill efficiency curve exact: utilization peaks at moderate lengths not maximum making very long prompts compute-inefficient even in the compute-bound phase — prefill peaks at 128-256. Longer wastes. Length matters.
