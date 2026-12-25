# Wave: entry 2624 (2026-12-25)

## 2624. amd official rocm documentation publishes strix halo memory optimization guide: gtt dynamic reclaimable not reserved, default 50 percent of ram, vram terminology confusion documented — vendor documentation — https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html
- Grade: A+ (vendor official documentation)
- Bucket: amd-memory. The vendor's own system optimization guide now exists and matches the project's amdmem design precisely: memory is mapped not partitioned, gtt is the user process pool, dynamic and reclaimable, default 50 percent. The vendor documents exactly the confusion (vram carveout gart used interchangeably) the target exists to resolve. amdmem is now backed by the vendor's operational guide verbatim — the strongest possible evidence tier, validating the recommended opt in standing conclusively.
