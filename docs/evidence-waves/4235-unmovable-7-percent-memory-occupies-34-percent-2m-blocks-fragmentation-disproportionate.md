# Wave: entry 4235 (2026-12-26)

## 4235. unmovable allocations make up less than 7 percent of total memory yet occupy 34 percent of 2m blocks making fragmentation disproportionately caused by small unmovable allocations — measurement — https://lwn.net/Articles/929492/

- Grade: A (production fleet measurement, Meta)
- Bucket: linux-memory. The fragmentation source quantified: tiny unmovable kernel allocations disproportionately fragment memory making fragmentation prevention about kernel placement not volume — fragmentation is kernel-caused. Small allocations block large. Placement matters not size.
