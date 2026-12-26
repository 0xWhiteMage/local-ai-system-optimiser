# Wave: entry 4707 (2026-12-26)

## 4707. over-aggressive memory residency on apple silicon causes ios swap thrashing dropping throughput 14x while even fully-resident streaming is 36 percent slower making unified memory offload margin-thin — measurement — https://atomgradient.github.io/MLXLayerStream/paper.pdf

- Grade: B (controlled measurement)
- Bucket: mac. The unified memory cliff replicated on mobile: offload streaming saves memory at steep speed cost and overshooting residency collapses into swap thrashing — 14x thrash penalty. thin margins. headroom critical.
