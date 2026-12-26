# Wave: entry 5855 (2026-12-26)

## 5855. nvidia vendor documentation confirms cudaMemGetInfo understates allocatable memory on unified memory because it ignores swap reclaimable pages and nvidia-smi memory usage reporting unsupported is expected on igpu making memory capacity measurement systematically misleading — vendor documentation — https://docs.nvidia.com/dgx/dgx-spark/known-issues.html

- Grade: A (vendor documentation)
- Bucket: gb10-evidence. Memory reporting vendor documented misleading: cudaMemGetInfo understates true capacity on uma making memory pressure assessment require swap aware accounting — measurement warning vendor confirmed.
