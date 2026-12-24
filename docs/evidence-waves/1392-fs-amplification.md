# Wave: entry 1392 (2026-12-24)

## 1392. filesystem io amplification measured: btrfs writes 32x the data ext4 4x xfs 2x; warm-cache reads still amplify 2-8x — systematic analysis — https://www.cs.utexas.edu/~vijay/papers/apsys17-ioamp.pdf
- Grade: A (peer-reviewed systematic measurement across five filesystems)
- Bucket: filesystems. Filesystem choice multiplies IO cost: overwrite write-amplification spans 2x (ext2/xfs) to 4x (ext4) to 32.65x (btrfs copy-on-write) — and small random reads amplify 2-8x even with warm cache. Model-loading and cache-write paths inherit filesystem amplification silently: the filesystem is a multiplier on every storage operation, and copy-on-write filesystems cost an order of magnitude more write IO.
