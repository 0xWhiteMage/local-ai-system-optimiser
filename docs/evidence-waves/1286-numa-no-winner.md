# Wave: entry 1286 (2026-12-24)

## 1286. numa policy truth: remote memory costs at most 20 percent single-threaded but no allocation policy wins universally — cacm numa challenges — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/
- Grade: A (peer-reviewed canonical reference, controlled multi-application measurement)
- Bucket: numa. The canonical NUMA finding: single-threaded remote access never degrades performance more than 20% even when ALL memory is remote — but multithreaded results split by application, with first-touch best for some and interleave best for others and no pattern a static rule can capture. NUMA placement policy is application-dependent — validating the project's refusal to automate NUMA tuning.
