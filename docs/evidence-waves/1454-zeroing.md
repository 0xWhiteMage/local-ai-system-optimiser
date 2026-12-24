# Wave: entry 1454 (2026-12-24)

## 1454. page zeroing consumes up to 40 percent of fault-handling time: security zeroing is the dominant cost inside minor faults — kernel measurement — https://doi.org/10.1145/2492408.2492414
- Grade: A (peer-reviewed kernel analysis)
- Bucket: page-faults. Inside the minor-fault cost: up to 40% is page zeroing — the kernel clearing pages for security before handing them over. Memory allocation speed is partly a memory-erasure cost: bandwidth consumed zeroing is bandwidth not available to the workload. Large-footprint first-touch is doubly expensive: fault overhead plus zeroing bandwidth.
