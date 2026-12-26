# Wave: entry 3429 (2026-12-26)

## 3429. memory allocator choice produces over 40 percent runtime and 30 percent memory consumption spread on the same multithreaded application: allocation mechanics are a first-order performance variable — measurement — http://ipsitransactions.org/journals/papers/tar/2017jan/p10.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The allocator variance documented: glibc jemalloc tcmalloc and hoard diverge widely with no universal winner — dlmalloc slowest but leanest. Yet another no-universal-answer layer beneath inference. Allocator selection is application-shaped and the os default is not optimal for all workloads.
