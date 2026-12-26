# Wave: entry 4885 (2026-12-26)

## 4885. cgroup v2 production experience shows rss is misleading while memory.current tells the truth but the truth is complicated because slack grows to fill cgroup limits without global pressure — production — https://www.usenix.org/system/files/lisa21_slides_down.pdf

- Grade: A+ (production operations experience, Meta/Facebook, LISA)
- Bucket: linux-memory. The memory accounting confusion production-validated: even correct counters mislead because slack filling makes current-usage interpretation workload-dependent — accounting hard. production-voiced. monitoring caveat.
