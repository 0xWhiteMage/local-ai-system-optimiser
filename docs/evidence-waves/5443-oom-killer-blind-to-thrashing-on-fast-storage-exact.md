# Wave: entry 5443 (2026-12-26)

## 5443. the oom killer never fires under page cache thrashing on fast flash because reclaim always makes progress technically while tasks wait 80-90 percent of time faulting making oom blind to the worst memory failure mode — facebook production motivation for psi — https://lore.kernel.org/all/20180514083353.GN12217@hirez.programming.kicks-ass.net/T/

- Grade: A (maintainer documentation, Facebook production)
- Bucket: oom-evidence. The thrashing blindness: oom only fires when reclaim fails completely but flash systems can thrash forever making pressure monitoring not oom counting the correct detection — documented production. validates psi based approaches.
