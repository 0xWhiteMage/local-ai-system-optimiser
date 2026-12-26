# Wave: entry 2709 (2026-12-26)

## 2709. kubernetes memory pressure guide: usage is not impact — identical 85 percent usage lines diverge by reclaimability, only cgroup psi some/full records the difference — operational documentation — https://kubememlens.com/guides/memory-pressure-psi-oom-events.md

- Grade: B+ (operational documentation, mechanism-correct)
- Bucket: containers. The clean statement of what the doctor's PSI detection measures: usage graphs cannot distinguish cache-heavy from anonymous-heavy memory pressure — only stall information records whether work actually stopped. Per-cgroup memory.pressure and memory.events high/max counters are the difference between throttled and killed. Any sustained full value means the whole container stopped — the exact semantics the doctor now surfaces at host level.
