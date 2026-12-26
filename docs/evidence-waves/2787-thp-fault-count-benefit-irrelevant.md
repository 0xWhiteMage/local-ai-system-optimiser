# Wave: entry 2787 (2026-12-26)

## 2787. kernel documentation itself downplays the thp fault-count benefit: almost completely irrelevant since it requires larger clear-page copy-page cost — only first-touch lifetime — vendor documentation — https://docs.kernel.org/admin-guide/mm/transhuge.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The vendor documentation concedes the honest accounting: the 512x reduction in fault count matters only at first touch for the mapping's lifetime, and is offset by per-fault clear-page cost. The real thp benefit is tlb pressure, not faults — and even the docs frame the trade as workload-dependent. Marketing copy that cites fault reduction is citing the irrelevant factor.
