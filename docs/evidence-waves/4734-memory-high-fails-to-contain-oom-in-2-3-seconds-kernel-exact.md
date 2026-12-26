# Wave: entry 4734 (2026-12-26)

## 4734. memory.high containment fails completely when reclaim cannot keep up because allocation delay rises only marginally past the threshold escalating to system oom within 2-3 seconds — kernel maintainer documentation — https://lore.kernel.org/lkml/20190723180700.GA29459@chrisdown.name/t/

- Grade: A- (kernel maintainer documentation)
- Bucket: linux-memory. The memory.high structural failure: throttling is too weak to contain allocation growth making the soft limit unreliable as isolation without swap headroom — containment fails. system oom. protection incomplete.
