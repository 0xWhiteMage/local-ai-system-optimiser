# Wave: entry 4034 (2026-12-26)

## 4034. kernel documentation admits meminfo counters overlap and memory does not add up with substantial differences for some workloads: system memory accounting is structurally imprecise — vendor documentation — https://www.kernel.org/doc/html/latest/filesystems/proc.html

- Grade: A+ (kernel documentation)
- Bucket: measurement. The memory accounting imprecision admitted by the kernel itself: meminfo counters overlap meaning total memory cannot be reconstructed from the pieces — memory observability has a structural error floor. Linux memory accounting is approximate by design. Memory arithmetic has systematic error.
