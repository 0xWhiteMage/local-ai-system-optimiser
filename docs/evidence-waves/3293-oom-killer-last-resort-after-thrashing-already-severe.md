# Wave: entry 3293 (2026-12-26)

## 3293. the linux oom killer fires only after swap is nearly exhausted and memory thrashing is already severe: killing is structurally too late to prevent the degradation it exists to stop — analysis — https://doi.org/10.1145/3361525.3361534

- Grade: A (peer-reviewed analysis)
- Bucket: linux-memory. The oom timing paradox documented: the killer prioritizes preserving progress over preserving performance — by design it waits until the damage is done. Memory thrashing is the interplay of allocator reclaimer and killer, none of which acts early. Explains why systems degrade for minutes before dying: the protection mechanism activates only after the failure mode is entrenched.
