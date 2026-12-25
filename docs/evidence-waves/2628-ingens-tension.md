# Wave: entry 2628 (2026-12-25)

## 2628. ingens asynchronous promotion trades fewer page faults for allocation latency: the tradeoff nullifies spatial locality benefits — osdi analysis — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf
- Grade: A (peer-reviewed analysis)
- Bucket: memory-management. The thp design tension documented: synchronous hugepage allocation costs fault latency, asynchronous promotion costs fault count — the kernel picked a compromise that sacrifices part of the benefit either way. There is no configuration that gets both — architectural evidence for why thp outcomes are workload dependent.
