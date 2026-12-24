# Wave: entry 1435 (2026-12-24)

## 1435. usb4 stream transport matches rdma latency without rdma hardware: p50 22-23 microseconds versus 67-80 for kernel ip over the same link — measured implementation — https://github.com/doctomoe2019/strix-dual-exp
- Grade: B+ (controlled implementation measurement, reproducible setup documented)
- Bucket: clustering. The kernel-IP tax measured on thunderbolt fabric: stock thunderbolt-net IP stack costs 67-80us round-trip while a direct DMA-ring stream transport achieves 22-23us — matching an RDMA baseline with zero RDMA hardware. The latency is software not physical: corroborates the USB4-latency-bound finding with mechanism proof, and the inference delta is real (30% faster than TCP-over-thunderbolt for tensor-parallel serving).
