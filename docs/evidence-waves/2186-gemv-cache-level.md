# Wave: entry 2186 (2026-12-25)

## 2186. gemv kernel performance is cache-level dependent with different winners per level: l1-resident favors dispatch elimination, l3-resident favors vendor tuning — the kernel optimum inverts across cache levels — measurement — https://annals-csis.org/Volume_47/drp/pdf/6278.pdf
- Grade: A- (controlled measurement)
- Bucket: cpu-inference. Even the fastest gemv implementation depends on which cache level the working set sits in — no kernel wins everywhere. Inference weight matrices span all levels by size: a single kernel choice is wrong for some layer always. Micro-evidence for kernel-optimas-dont-port inside the cache hierarchy itself.
