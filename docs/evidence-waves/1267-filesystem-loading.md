# Wave: entry 1267 (2026-12-24)

## 1267. filesystem choice barely matters for sequential model loading but zfs random-io collapses 13x: ext4 xfs both near-nvme-raw — measured comparisons — https://gigagpu.com/zfs-vs-ext4-gpu-server-models/
- Grade: B (controlled same-drive comparison, multiple corroborating studies)
- Bucket: storage. Model-loading filesystem comparison: ext4/XFS/Btrfs load 40GB models within a second of each other (~8-9s) while ZFS costs 10-15% overhead — but ZFS 4K random IOPS collapses to 6-13k versus ext4's 81k. Cold-cache startup shows clear filesystem differences that mostly vanish warm. For inference hot paths the filesystem barely matters; for metadata-heavy or random workloads it matters enormously.
