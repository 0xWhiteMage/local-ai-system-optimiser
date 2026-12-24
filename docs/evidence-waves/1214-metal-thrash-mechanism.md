# Wave: entry 1214 (2026-12-24)

## 1214. metal residency thrashing mechanism: above the wired threshold every command buffer re-wires all allocations — 3.4x slowdown quantified — MoltenVK issue 2890 — https://github.com/KhronosGroup/MoltenVK/issues/2890
- Grade: A- (kernel-stack-instrumented diagnosis, controlled enable/disable comparison)
- Bucket: apple-memory. The Metal eviction-rewire failure mechanism documented in detail: once wired allocations exceed the threshold (~13.7 GiB on a 24GB M4 Pro), every command-buffer submission evicts and re-wires — 521k wire events in 9 seconds with 70% of submit thread time in the kernel — cutting frame rate from 8.8 to 2.5 fps. Residency set size versus the wired limit is the controlling variable; below the threshold performance is identical.
