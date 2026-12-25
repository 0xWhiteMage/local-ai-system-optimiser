# Wave: entry 2042 (2026-12-25)

## 2042. memory.high throttle diagnosis via psi documented in production kubernetes: sustained some-avg10 above a few percent already a problem — no oom needed — operational runbook — https://www.michal-drozd.com/en/blog/cgroup-v2-memory-high-psi-kubernetes/
- Grade: B+ (production operational documentation)
- Bucket: containers. The psi-based detection recipe for the memory.high silent-strangulation failure mode documented in production: p99 spikes without oom, diagnosed through stall shares not event counts. Directly actionable methodology matching the project's cgroup detection — psi is the correct signal, thresholds of a few percent are already latency-relevant. Reinforces the memory.high versus memory.max distinction evidence.
