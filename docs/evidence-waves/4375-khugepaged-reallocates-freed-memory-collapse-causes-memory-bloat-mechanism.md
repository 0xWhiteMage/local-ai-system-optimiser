# Wave: entry 4375 (2026-12-26)

## 4375. khugepaged unnecessarily migrates memory into new superpages and effectively reallocates freed memory causing severe memory bloat: the collapse daemon actively wastes memory — measurement — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: thp. The khugepaged bloat mechanism documented: background collapse reallocates memory the application freed making thp memory-amplifying — khugepaged reallocates. Freed memory returns. thp bloat confirmed.
