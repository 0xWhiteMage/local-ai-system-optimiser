# Wave: entry 4147 (2026-12-26)

## 4147. virtio-balloon vm deflation is 362 times slower than optimal because guest-hypervisor communication dominates the operation: memory elasticity is protocol-bound not memory-bound — measurement — https://www.sra.uni-hannover.de/Publications/2025/hyperalloc-eurosys/wrenger_25_eurosys.pdf

- Grade: A- (eurosys measurement)
- Bucket: linux-memory. The balloon protocol tax quantified: vm memory resizing is bottlenecked by communication protocol not memory copying making memory elasticity a protocol design problem — vm memory flexibility is communication-limited. The pipe is narrow. Resizing speed is protocol speed.
