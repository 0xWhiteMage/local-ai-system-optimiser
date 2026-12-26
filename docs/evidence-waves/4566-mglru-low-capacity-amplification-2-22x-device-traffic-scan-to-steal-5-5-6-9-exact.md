# Wave: entry 4566 (2026-12-26)

## 4566. mglru produces 2.22x device traffic amplification at 64gb capacity with kswapd scanning 5.5-6.9 pages per page reclaimed versus classic lru scan-to-steal ratio of 1.0 making mglru costly under deep memory pressure — measurement — https://arxiv.org/abs/2608.12103

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The mglru pressure cost documented: scanning efficiency collapses under deep pressure making mglru trade capacity savings for cpu cost exactly when memory is scarcest — mglru scans 5.5-6.9x. Pressure cost. Tradeoff real.
