# Wave: entry 5205 (2026-12-26)

## 5205. hipmalloc on strix halo is limited to the 8gb bios carveout per allocation while managed memory reaches the full pool making allocation api choice capacity-determinative — upstream issue — https://github.com/ROCm/ROCm/issues/6004

- Grade: B+ (upstream documented)
- Bucket: amd. The allocation semantics split: coarse versus managed allocation determines usable capacity making the api choice a memory decision — documented.
