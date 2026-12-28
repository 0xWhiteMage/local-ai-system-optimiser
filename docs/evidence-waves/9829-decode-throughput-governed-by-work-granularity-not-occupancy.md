# Wave: entry 9829 (2026-12-26)

## 9829. Controlled ablations on H100 of compressed-resident LZ77 GPU decode: throughput is governed NOT by occupancy, compute, address scatter, or launch parallelism — the standard optimisation targets — but by work granularity, because a short match leaves most lanes of a cooperating warp idle, a 3.5x throughput span (212-744 GB/s) as average match length grows 32 to 1024 bytes while real data sits at the low end (mean match 6.5-10.1 bytes). Once the mechanism is correctly identified, an encode-side lever improves compression ratio AND decode throughput simultaneously on all eight tested datasets with no exceptions — enwik9 throughput rises 78% with no decode-kernel change. Kernel optimisation aimed at the wrong mechanism is wasted: the lever was upstream of the kernel the whole time. Profiling occupancy and compute utilization would never have found this. Mechanism-first measurement beats metric-first tuning. https://arxiv.org/abs/2607.18541

- Grade: A
- Bucket: measurement-validity
