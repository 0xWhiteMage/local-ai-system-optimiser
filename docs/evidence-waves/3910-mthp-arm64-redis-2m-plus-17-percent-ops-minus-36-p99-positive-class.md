# Wave: entry 3910 (2026-12-26)

## 3910. multi-sized thp on arm64 gives redis plus 17 percent throughput and minus 36 percent p99 latency with 2m pages: hugepage outcomes flip positive on arm64 with proper multi-size support — measurement — https://lpc.events/event/18/contributions/1721/attachments/1577/3281/mTHP_LPC2024.pdf

- Grade: A- (linux plumbers measurement)
- Bucket: linux-memory. The thp architecture-dependence documented: where x86 measurements show redis regressions the arm64 contpte multi-size implementation shows improvements — thp outcomes are implementation-and-architecture-dependent not policy-universal. Hugepage evidence cannot transfer across architectures. Thp stays experimental because even the sign is platform-dependent.
