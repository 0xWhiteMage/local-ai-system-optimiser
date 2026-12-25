# Wave: entry 2427 (2026-12-25)

## 2427. page table walks consume up to 90 percent of execution cycles when page tables are remote: local page tables with remote data still costs 3x — peer-reviewed measurement — https://retoachermann.ch/static/papers/achermann-2020-mts.pdf
- Grade: A (asplos peer-reviewed)
- Bucket: numa. The hidden numa cost quantified: page-table placement matters independently of data placement — walks dominate cycles when page tables are remote. Numa correctness is multi-layered: even correct data placement leaves performance on the table if page tables are misplaced. The first-touch-is-the-variable evidence gains a second mechanism: metadata placement.
