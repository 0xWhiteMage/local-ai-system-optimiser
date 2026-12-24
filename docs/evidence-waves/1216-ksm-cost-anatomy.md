# Wave: entry 1216 (2026-12-24)

## 1216. ksm cost anatomy: scan rate defaults cover 64gb per hour; bookkeeping can consume savings; write faults add 1-2 microseconds — cost analysis — https://blog.lbenicio.dev/post/2026/02/20/the-anatomy-of-kernel-samepage-merging-page-fingerprinting-the-stable-tree-and-the-cost-of-deduplication/
- Grade: B (detailed kernel-mechanism analysis with quantified cost model)
- Bucket: ksm. KSM's four cost categories quantified: scan CPU (default ~5000 pages/s means a 64 GiB address space takes an hour per pass), rmap bookkeeping (tens of bytes per candidate page — meaningful when dedup ratio is low), write-fault latency (+1-2us from COW unsharing — measurable on latency-sensitive workloads), and security surface. KSM is for high-identical-page low-write workloads — exactly what inference is not.
