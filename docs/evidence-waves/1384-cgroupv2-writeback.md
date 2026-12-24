# Wave: entry 1384 (2026-12-24)

## 1384. cgroup v2 silently multiplies writeback budgets: the 100mb dirty_bytes limit became per-container not global — silent io storm postmortem — https://developer.upsun.com/posts/how-it-works/how-we-caught-a-silent-io-storm-before-it-hit-production
- Grade: A- (production incident postmortem with kernel mechanism analysis)
- Bucket: writeback. A cgroup-v2 migration trap: dirty_bytes semantics changed silently — cgroup v1 has one global writeback budget, cgroup v2 enables per-cgroup writeback, so a 100MB limit tuned for the whole host became 100MB per container. Fleet-wide IO behaviour changed with no config change. Kernel-writeback semantics are cgroup-version-dependent: tuning validated on v1 does not transfer to v2.
