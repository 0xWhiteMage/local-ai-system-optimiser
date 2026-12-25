# Wave: entry 2403 (2026-12-25)

## 2403. amd official rocm documentation explains strix halo memory model: gtt is dynamic and reclaimable, default approximately 50 percent ram, not a physical partition — vendor documentation — https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html
- Grade: A+ (vendor documentation)
- Bucket: amd-memory. The amdmem evidence base completed: amd's own documentation confirms the gtt semantics the target implements — mapped not partitioned, dynamic, reclaimable. Vendor-documented guidance for adjusting memory availability matches the project's recommended opt-in design. This is the strongest tier of evidence in the pipeline: the vendor publishes what the tool automates. amdmem's recommended standing is fully vendor-supported.
