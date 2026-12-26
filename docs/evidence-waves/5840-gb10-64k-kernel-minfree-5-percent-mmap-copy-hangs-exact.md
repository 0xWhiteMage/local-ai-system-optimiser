# Wave: entry 5840 (2026-12-26)

## 5840. gb10 64k page kernels raise min free kbytes to 5 percent of ram with transparent hugepages and hang cuda copies from file backed mmaps making eager loading mandatory and the memory cost of 64k kernels exact — reproducible multi host measurement — https://github.com/OnixResearch/spark-nixos

- Grade: B+ (reproducible measurement)
- Bucket: gb10-evidence. 64k kernel cost quantified further: 5 percent ram loss to watermark inflation plus mmap copy hangs make 4k kernels strictly preferable on unified memory gb10 — kernel choice evidence hardened.
