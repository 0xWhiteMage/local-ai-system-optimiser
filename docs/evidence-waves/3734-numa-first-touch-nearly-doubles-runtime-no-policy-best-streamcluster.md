# Wave: entry 3734 (2026-12-26)

## 3734. numa policy choice nearly doubles runtime for some workloads with neither first-touch nor interleave best universally: memory placement policy is workload-shaped at 2x magnitude — measurement — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/

- Grade: A+ (peer-reviewed measurement)
- Bucket: numa. The policy-sensitivity magnitude documented in cacm: streamcluster runs nearly 2x faster interleaved than first-touch while other workloads reverse — the default linux policy is wrong for a large class of applications and manual interleaving degrades others by 38 percent. Numa placement is a per-workload decision no os default can make. Validates no-single-policy findings.
