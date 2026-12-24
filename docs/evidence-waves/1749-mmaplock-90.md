# Wave: entry 1749 (2026-12-24)

## 1749. mmap_lock wastes up to 90 percent of execution time in apache at high thread counts — concurrent address-space operations serialize in the kernel even on linux 6.8 — sosp measurement — https://dl.acm.org/doi/abs/10.1145/3731569.3764807
- Grade: A (peer-reviewed SOSP measurement)
- Bucket: kernel-scalability. The mmap_lock serialization finding quantified for real applications: up to 90% of execution time waiting on the address-space lock at high thread counts — multithreaded allocation-heavy workloads hit a kernel wall that no userland tuning fixes. Corroborates the stable-mappings design principle with extreme numbers: allocation churn is not just slow, it is serialized against everything else in the process.
