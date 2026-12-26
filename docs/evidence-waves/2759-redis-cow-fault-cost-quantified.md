# Wave: entry 2759 (2026-12-26)

## 2759. redis thp fork-cow mechanism quantified: 2mb hugepage costs 0.25ms per copy-on-write fault — persistence fork triggers whole-process cow in a busy instance — prctl per-process disable merged upstream — vendor documentation and upstream analysis — https://github.com/redis/redis/pull/7381

- Grade: A- (upstream measurement and vendor documentation)
- Bucket: linux-memory. The redis thp harm mechanism in numbers: copy-on-write of a huge page costs 0.25ms because the whole 2mb must copy at once — a busy instance forks for persistence and thousands of pages cow within event loops, each at hugepage granularity. The mitigation merged upstream is process-level (prctl) not system-level — evidence that even the strongest thp opponents solve it per-process, which is exactly what madvise-mode system configuration achieves by default. Thp harm is access-pattern-specific: sequential inference weights never fork-cow, so the redis mechanism does not transfer — again the experimental-tier shape.
