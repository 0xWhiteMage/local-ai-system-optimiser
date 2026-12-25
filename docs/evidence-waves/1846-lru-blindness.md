# Wave: entry 1846 (2026-12-25)

## 1846. kernel lru cannot see when model pages reach the gpu: once loaded to the xpu the host copy is dead weight, but the kernel keeps it cached because sampling cannot detect the transfer — eviction overhead lands on the critical path — ppc/maio measurement — https://nllqi2fkfy-prod.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed systems measurement)
- Bucket: memory-management. The semantic blindness of kernel caching quantified: model pages are write-once-consume-elsewhere, so their host-side popularity signal is meaningless — lru protects exactly the pages that will never be needed again. And the 45% capacity cliff replicated independently: available page cache at 45% of model size costs +38% load latency. Inference-aware cache policy is a real research frontier because the default policy is semantically wrong for this workload.
