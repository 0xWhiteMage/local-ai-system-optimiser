# Wave: entry 1449 (2026-12-24)

## 1449. core parking saves little because c1e is already good: idle power management needs work coalescing to deepen idle periods not just deeper states — google isca analysis — https://www.barroso.org/publications/isca2011.pdf
- Grade: A (peer-reviewed, canonical warehouse-scale analysis)
- Bucket: power-management. The idle-power trap: core/socket parking provides little benefit because processors already enter C1E on HLT — idle power is already low per instant. Real savings require reshaping work to coalesce idle periods long enough for deep states. Idle power is a scheduling problem, not just a hardware-state problem.
