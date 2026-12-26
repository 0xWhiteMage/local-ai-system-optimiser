# Wave: entry 2965 (2026-12-26)

## 2965. kernel documentation: writing min_free_kbytes permanently disables the kernel automatic adjustment including the thp-driven raise — too low causes subtle deadlock-prone breakage, too high ooms instantly — kernel documentation — https://kernel.org/doc/html/latest/admin-guide/sysctl/vm.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The manual-override-lockin documented: the watermark control is self-tuning until first written, after which the administrator owns every consequence including interactions with thp pageblock reserves. Validates the watermark-scale-factor approach over min-free rewriting: scaling the existing automatic computation preserves kernel adaptation rather than replacing it. Tunables with automatic defaults carry hidden lock-in costs.
