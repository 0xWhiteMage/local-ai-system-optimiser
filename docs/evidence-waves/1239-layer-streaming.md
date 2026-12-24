# Wave: entry 1239 (2026-12-24)

## 1239. layer streaming trade-offs measured: tps scales linearly with resident ratio; over-aggressive residency thrashes swap 14x; even full residency streaming is 36 percent slower — MLX layer-streaming — https://atomgradient.github.io/MLXLayerStream/paper.pdf
- Grade: B+ (controlled three-device study, public benchmark data)
- Bucket: offload-streaming. Layer-streaming economics on Apple Silicon: throughput scales linearly with the resident-layer ratio; over-aggressive residency triggers iOS swap thrashing and collapses TPS 14x; even 100%-resident streaming costs 36% versus baseline. Streaming is a capacity escape hatch with measured costs at every point — never a free lunch.
