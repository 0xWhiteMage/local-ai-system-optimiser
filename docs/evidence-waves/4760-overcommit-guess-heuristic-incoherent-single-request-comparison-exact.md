# Wave: entry 4760 (2026-12-26)

## 4760. the default overcommit heuristic compares elaborate reclaimable-memory estimation against a single allocation request with no context so two half-size allocations pass where one full fails making the check logically incoherent — kernel maintainer analysis — https://lore-kernel.gnuweeb.org/lkml/20190417150551.GA23013@cmpxchg.org/T/

- Grade: A+ (kernel maintainer analysis)
- Bucket: linux-memory. The overcommit incoherence documented: the heuristic both overestimates precision and applies it nonsensically making default memory accounting neither reliable protection nor honest accounting — logically broken. maintainer-confirmed. heuristic void.
