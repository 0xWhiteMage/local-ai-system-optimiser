# Wave: entry 4795 (2026-12-26)

## 4795. hard memory containment requires memory.max plus swap.max equals zero because memory.high alone stalls without killing and oom.group can wipe coordinators making correct cgroup isolation non-obvious — measurement — https://memcage.hermanity.dev/paper/

- Grade: C+ (single-system measurement, documented harness)
- Bucket: linux-memory. The containment recipe measured: correct memory isolation needs three interacting settings with failure modes at each making naive cgroup limits unreliable — multi-setting required. failure-prone. documented recipe.
