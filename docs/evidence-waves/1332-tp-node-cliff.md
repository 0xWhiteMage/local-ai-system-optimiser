# Wave: entry 1332 (2026-12-24)

## 1332. tp scaling beyond node boundary degrades decode catastrophically: ttft improves to 30ms but tpot balloons to 11.56ms when crossing nodes — communication pattern study — https://arxiv.org/html/2507.14392v1
- Grade: A- (controlled multi-node scaling measurement)
- Bucket: parallelism. The node-boundary cliff measured: TP within a node scales all metrics well (NVLink absorbs all-reduce), but crossing to inter-node TP inverts decode — TPOT degrades 13x while TTFT still improves because prefill is compute-bound regardless. Decode is communication-frequency-bound: inter-node tensor parallelism trades exactly the wrong resource. Parallelism degree must respect interconnect topology.
