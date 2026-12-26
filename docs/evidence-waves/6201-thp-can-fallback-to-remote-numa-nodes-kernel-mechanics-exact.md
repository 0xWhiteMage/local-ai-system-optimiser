# Wave: entry 6201 (2026-12-26)

## 6201. kernel documentation confirms hugepage allocation can fall back to remote numa nodes trading latency for page size making thp and numa locality interact adversarially — kernel documentation — https://github.com/xen0n/linux/commit/76e654cc91bbe627aa6067916f02a4d3ac041620

- Grade: A (kernel documentation)
- Bucket: linux-evidence. Thp numa interaction documented: hugepages may silently be remote making thp benefits offset by latency on numa systems — interaction evidence.
