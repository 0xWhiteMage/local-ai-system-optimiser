# Wave: entry 2864 (2026-12-26)

## 2864. linux overcommit cannot practically be disabled: applications allocate vast virtual memory never used, and fork copy-on-write doubles virtual usage transiently — strict mode breaks normal unix behavior — documentation — https://inoio.de/blog/2024/09/01/kubernetes-memory/

- Grade: B+ (documentation)
- Bucket: linux-memory. The overcommit design constraint documented: strict non-overcommit breaks the unix process model itself — fork requires transient virtual doubling that cow makes free only under overcommit. Memory commitment is a virtual accounting question separate from physical management: the same physical memory can support very different virtual configurations. Capacity planning must distinguish the virtual commitment layer from the physical reclaim layer.
