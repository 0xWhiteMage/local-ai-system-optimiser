# Wave: entry 3741 (2026-12-26)

## 3741. the oom killer selects wrong victims on large many-core systems because rss counters are approximate per-cpu: the kernel required a fix to use precise slower counters — measurement — https://github.com/openSUSE/kernel/commit/5898aa8f9a0b42fe1f65c7364010ab15ec5c38bf

- Grade: A (upstream kernel commit)
- Bucket: linux-memory. The victim-selection measurement error documented upstream: per-cpu rss approximation误差 reaches tens of megabytes on 250-cpu machines making the badness ranking wrong — the oom killer's accuracy depends on machine scale. Kernel accounting precision is hardware-size-dependent. Wrong-process kills are measurement artifacts.
