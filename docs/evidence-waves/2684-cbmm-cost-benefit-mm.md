# Wave: entry 2684 (2026-12-26)

## 2684. cbmm financial advice for kernel memory managers: soft page faults lasting 25ms occur every 100ms from hugepage compaction — linux hugepage implementation distributed across 8 files — cost-benefit principle — wisconsin systems research — https://pages.cs.wisc.edu/~markm/papers/cbmm-extended.pdf

- Grade: A- (systems research, peer-reviewed)
- Bucket: linux-memory. The tail-latency mechanism of hugepage allocation quantified: one 25ms fault per 100ms means one request per 100ms violates any latency objective — this is why Redis, MongoDB and others advise disabling THP. The diagnosis of kernel memory management: inconsistent opaque behavior from information-poor policymaking, cost-unawareness, and implementations distributed across subsystems. The corrective principle — userspace benefit must outweigh userspace cost, measured empirically per workload — is the academic form of this project's evidence-gated posture: no universal policy survives measurement.
