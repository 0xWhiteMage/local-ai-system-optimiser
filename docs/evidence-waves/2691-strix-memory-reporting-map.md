# Wave: entry 2691 (2026-12-26)

## 2691. ram gtt and gpu memory on strix halo mapped: every tool in the stack reports a different size for gpu memory — vram gtt and system memory boundaries documented — reference documentation — https://howquant.dev/reference/strix-halo-memory-gtt/

- Grade: C+ (technical reference documentation)
- Bucket: amd-memory. The reporting-babylon mapped: on unified memory every layer of the stack (BIOS, kernel, driver, runtime) reports a different GPU memory number, and operators mistake one for another. Documentation-level support for why amdmem exists: without explicit TTM pages_limit configuration the effective GPU memory ceiling is whatever the default topology produced, invisible to the operator.
