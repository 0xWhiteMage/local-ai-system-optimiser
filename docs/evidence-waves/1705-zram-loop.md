# Wave: entry 1705 (2026-12-24)

## 1705. swappiness 200 with zram caused a production reclaim loop: per-cgroup policy split made system cgroups prefer anonymous memory while pods re-faulted file cache; lowering to 60 cut major faults four orders of magnitude and read iops 33-100x — kubernetes node measurement — https://ignacioballester.com/articles/zram-swap-reclaim-loop/
- Grade: A- (production measurement with before/after and mechanism)
- Bucket: memory-management. Complicates the swappiness-semantics correction: high swappiness IS correct zram policy in isolation, but cgroup-scoped reclaim makes the same value workload-position-dependent — pods unable to swap were stripped of file cache in a refault loop. Reclaim policy is per-cgroup, so a global knob interacts with container topology. The fix was LESS swapping preference, not more — the exact inverse of universal zram advice, validated by 4-order-of-magnitude fault reduction.
