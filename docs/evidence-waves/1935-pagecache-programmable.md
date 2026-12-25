# Wave: entry 1935 (2026-12-25)

## 1935. programmable page cache cuts model loading 79 percent by matching prefetch to xpu affinity and io templates: kernel cache policy itself is the optimization surface — fast measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed)
- Bucket: io-storage. The page cache is becoming programmable because default policies cannot serve inference loading: prefetch tuned to the actual access pattern outperforms every fixed strategy. Evidence that the kernel's one-size cache policy is the bottleneck for model loading — and that the fix is moving into kernel-configurable machinery. Aligns with the readahead evidence: sequential large-file loading is poorly served by defaults tuned for random small-file workloads.
