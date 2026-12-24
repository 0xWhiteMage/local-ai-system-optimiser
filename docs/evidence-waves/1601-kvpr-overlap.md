# Wave: entry 1601 (2026-12-24)

## 1601. partial recomputation beats pure offload: transferring some activations while recomputing the rest overlaps pcie transfer with gpu compute — 35.8 percent lower latency — kvpr measurement — https://aclanthology.org/2025.findings-acl.997.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: serving-memory. The offload-recompute binary is false: splitting the KV cache into transfer-plus-recompute portions overlaps PCIe latency with GPU compute, beating both pure strategies by 35-46%. As GPUs get faster or caches grow, full overlap gets harder — the offload bottleneck migrates to PCIe bandwidth, validating the project's PCIe link-width detection as serving-critical infrastructure.
