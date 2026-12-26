# Wave: entry 3219 (2026-12-26)

## 3219. invoking compaction or reclamation almost certainly outweighs any benefit of using a huge page: the fallback cost-benefit arithmetic is structurally unfavorable — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The economic case against reactive compaction: a tlb miss costs tens of nanoseconds while compaction costs milliseconds — the break-even requires implausibly long hugepage residence. The kernel falls back to compaction because it cannot model the tradeoff, not because the tradeoff is favorable. Hugepage benefit claims that ignore allocation path costs are systematically overstated.
