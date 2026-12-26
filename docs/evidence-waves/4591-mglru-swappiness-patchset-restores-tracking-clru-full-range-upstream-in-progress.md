# Wave: entry 4591 (2026-12-26)

## 4591. kernel patchset restores swappiness effectiveness on mglru using refault-based scan balancing with results tracking classic lru across the full range after the fix confirming the knob was broken before — upstream patchset — https://lists.openwall.net/linux-kernel/2026/11/14/1732

- Grade: A (upstream kernel patchset)
- Bucket: linux-memory. The swappiness repair confirmed upstream: maintainers acknowledge mglru weakly honors swappiness because fallback logic overrides the scan bias with pgsteal file at swappiness 1 being 745k versus 6.6m for clru — knob broken confirmed. Fix in progress. Read-only validated.
