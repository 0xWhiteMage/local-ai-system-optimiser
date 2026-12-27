# Wave: entry 9457 (2026-12-26)

## 9457. KV-transfer layout evidence: conventional token-first KV layout, optimized for bulk transfer, requires all layers to arrive before inference can begin — inflating time-to-first-token structurally; layer-first layout with fine-grained transfers enables overlapping subsequent-layer transfer with early-layer computation, cutting P50 warm-start TTFT 11.4% on a 6912-token prefix — cache memory layout is a latency variable independent of transfer bandwidth. https://arxiv.org/abs/2612.05370

- Grade: B+
- Bucket: memory-hierarchy
