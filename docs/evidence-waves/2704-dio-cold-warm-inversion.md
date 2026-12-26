# Wave: entry 2704 (2026-12-26)

## 2704. direct io fastest cold on all five nvme systems 16-76 percent but mmap wins warm — the benefit inverts with cache state and storage speed — smb warm 29x slower with dio — cross-system measurement — https://github.com/ggml-org/llama.cpp/discussions/34032

- Grade: B+ (controlled cross-system measurement)
- Bucket: storage-loading. The load-mode answer is cache-state-dependent, measured across six systems: dio wins every cold comparison on NVMe but loses warm, and the crossover moves with storage speed — SATA cold gain 1.7s versus warm loss 8.9s, network storage catastrophic. Even the usage-split question (are cold or warm loads more common?) is workload-shaped: production fresh-processes are cold-dominated, development reload loops are warm-dominated. No universal default exists for even a binary flag — replication of the operating-point finding at the storage layer.
