# Wave: entry 4531 (2026-12-26)

## 4531. 23 percent of production servers cannot allocate even a single 2mb contiguous page rising to 59 percent for 32mb making hugepage allocation practically impossible in production — measurement — https://kevinrsx.github.io/publications/contiguitas_isca23.pdf

- Grade: A (production measurement, Meta fleet)
- Bucket: linux-memory. The production fragmentation documented: quarter of servers lack 2mb contiguity making hugepage-dependent optimization unreliable at scale — 23 percent cannot allocate 2mb. Fragmentation severe. Hugepages unreliable.
