# Wave: entry 2188 (2026-12-25)

## 2188. nvfp4 quantization is what makes dual-spark scaling break even: bf16 and fp8 scale 0.84-0.94x across nodes while nvfp4 reaches 1.02-1.43x — capacity expansion enabling configuration — cluster measurement — https://arxiv.org/html/2611.20289v1
- Grade: A- (controlled cluster measurement)
- Bucket: gb10-platform. The cluster-scaling verdict on sparks refined: scaling beyond one node only pays at nvfp4 — larger quants don't overcome the staging overhead. Second nodes are a capacity expansion (bigger models) not a speed expansion for anything but the smallest datatypes. Quantization level determines whether distributed inference helps at all — the interconnect tax consumes everything the larger formats would gain.
