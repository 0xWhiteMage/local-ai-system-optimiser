# Wave: entry 2690 (2026-12-26)

## 2690. same bios uma setting different gtt and ttm values across three strix halo machines: 97.66 versus 15.24 gib with identical firmware-visible configuration — configuration history matters — careful negative methodology — https://deshimarusakaguchi.com/lab/local-ai-cluster/memory-vulkan-strix-halo/

- Grade: C+ (documented operator observation, honest negatives)
- Bucket: amd-memory. The configuration-history trap documented: identical BIOS UMA settings coexist with 6x different GTT totals across machines, and the author correctly refuses to attribute the difference without controlled isolation — firmware, distribution, package builds and configuration history all confound. Exemplar of measurement honesty: the negative result (we cannot explain this) is reported rather than a guess. Validates amdmem's explicit-configuration posture: only deliberate controlled writes produce predictable memory topology.
