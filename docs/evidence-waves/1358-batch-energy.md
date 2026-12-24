# Wave: entry 1358 (2026-12-24)

## 1358. batch-size energy curve quantified: steepest per-token energy drop between batch 32 and 256 then plateau — overall 2-3 fold spread — tokenpowerbench — https://arxiv.org/html/2512.03024
- Grade: A (systematic measurement across six model families)
- Bucket: energy-batching. The batching energy curve measured: per-token energy drops steeply from batch 32-256 (GPUs move from <50% to near-full utilization; 25% cut on 70B) then flattens — total spread 2-3x across the batch range. Energy-efficient serving is utilization-maximizing serving: idle capacity is the waste, not the work. Latency trades against it strictly — the efficiency/interactivity frontier is real.
