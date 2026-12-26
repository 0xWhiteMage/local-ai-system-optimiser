# Wave: entry 2693 (2026-12-26)

## 2693. gb10 inference wiki clock chapter: prefill slows 1.5-2.5 percent per 100mhz below 2.4ghz, memory-bound decode test kernel lost nothing under 2200 while compute-bound lost 10 percent — nvidia-smi temperature runs 7-17c below the zone the ec acts on — curated synthesis — https://github.com/sovereignbrah/gb10-inference-wiki/blob/main/13-clocks-thermal-power.md

- Grade: B+ (curated multi-source synthesis)
- Bucket: gb10-clocks. The telemetry-mismatch warning quantified: the temperature nvidia-smi reports runs 7-17C below the zone the embedded controller actually acts on, and power covers only the GPU rail (a fifth to half of wall depending on load) — dashboards structurally understate the thermal margin being consumed. Multi-node cap discipline: tensor-parallel nodes wait for the slowest at each layer, so caps must match across nodes and the slowest is not always the hottest. Per-phase dose-response now measured at fine granularity: prefill 1.5-2.5 percent per 100MHz.
