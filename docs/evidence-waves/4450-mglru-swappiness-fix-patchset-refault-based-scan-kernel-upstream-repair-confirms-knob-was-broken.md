# Wave: entry 4450 (2026-12-26)

## 4450. kernel patchset fixes swappiness behavior on mglru using refault-based scan calculation after confirming fallback logic overrides the bias making swappiness impact much smaller than intended — kernel patch — https://lists.openwall.net/linux-kernel/2026/11/14/1732

- Grade: A (kernel maintainer patchset)
- Bucket: linux-memory. The upstream confirmation documented: kernel maintainers acknowledge swappiness is broken on mglru and are repairing it with refault-based scanning — upstream confirms broken. Fix in progress. Knob was void.
