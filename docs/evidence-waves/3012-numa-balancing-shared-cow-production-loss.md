# Wave: entry 3012 (2026-12-26)

## 3012. numa balancing degrades multi-terabyte multi-socket database production workloads through excessive migration of shared copy-on-write pages: high iowait with unquantified performance loss — kernel patch documentation — https://lists.openwall.net/linux-kernel/2018/01/17/10

- Grade: A- (kernel patch production documentation)
- Bucket: numa. The shared-memory pathology in numa balancing: pages shared across processes migrate uselessly because no single correct node exists — the balancing machinery churns memory that cannot be correctly placed. Inference servers share model pages across worker processes, matching the pathological pattern exactly. Another mechanism for the autonuma-harm evidence, workload-pattern-specific.
