# Wave: entry 4227 (2026-12-26)

## 4227. two containers at identical 85 percent memory usage show opposite performance outcomes depending on memory composition: usage metrics cannot distinguish healthy from degraded memory states — measurement — https://kubememlens.com/guides/memory-pressure-psi-oom-events.md

- Grade: B+ (kernel mechanism documentation)
- Bucket: linux-memory. The usage-impact disconnect documented: identical memory usage produces opposite performance depending on whether memory is droppable cache or essential anonymous memory making usage-based monitoring meaningless — usage is not impact. Memory composition matters. Psi measures impact.
