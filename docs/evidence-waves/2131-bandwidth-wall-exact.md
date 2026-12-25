# Wave: entry 2131 (2026-12-25)

## 2131. strix halo decode hits the measured bandwidth wall exactly: 25 tok/s at 217 gb/s effective of 231 measured — but the production kernel was not the microbenched kernel — engine forensics — https://papers.hanzo.ai/pdfs/hanzo-rocm-inference.pdf
- Grade: A- (kernel-level engine forensics on target hardware)
- Bucket: amd-platform. The bandwidth-wall validation at its most direct: decode throughput equals active-bytes divided by achieved bandwidth — physics, not software. But the same paper documents the trap: the standalone microbench hit 227 gb/s while the actually-wired kernel used a serial loop — believing the bandwidth wall when the kernel was wrong. Verify the production kernel before concluding hardware limits.
