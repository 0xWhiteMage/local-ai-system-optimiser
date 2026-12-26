# Wave: entry 4850 (2026-12-26)

## 4850. default overcommit heuristics produce false-positive mmap rejections when dying cgroups pin page cache that would actually drop under pressure making allocation failures occur despite available memory — kernel documentation — https://lore-kernel.gnuweeb.org/lkml/20190417150551.GA23013@cmpxchg.org/T/

- Grade: A+ (kernel maintainer documentation)
- Bucket: linux-memory. The false rejection class: memory allocations fail while memory exists because accounting cannot classify zombie-cgroup pages making overcommit guesswork doubly broken — false positives. accounting wrong. maintainer-documented.
