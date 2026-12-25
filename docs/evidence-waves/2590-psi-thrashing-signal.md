# Wave: entry 2590 (2026-12-25)

## 2590. psi pressure stall information exposes memory thrashing directly: full stall metric identifies when all tasks stall simultaneously, kernel native, cheap to read — kernel documentation — https://docs.kernel.org/accounting/psi.html
- Grade: A- (kernel documentation)
- Bucket: memory-management. The memory health signal the kernel already provides: psi full stall distinguishes productive pressure from thrashing — a state where cycles go to waste entirely. Userspace trigger registration supports event driven response. Memory monitoring should use psi rather than free memory percentages — vendor documented mechanism, read only detection candidate.
