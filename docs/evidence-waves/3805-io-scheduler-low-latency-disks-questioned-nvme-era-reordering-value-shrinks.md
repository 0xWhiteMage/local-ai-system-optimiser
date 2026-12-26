# Wave: entry 3805 (2026-12-26)

## 3805. io schedulers provide diminishing value on low-latency nvme disks because reordering opportunities shrink when device latency approaches syscall overhead: the scheduler layer is increasingly vestigial — measurement — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The io scheduler relevance question documented: fast storage devices reorders requests internally making os-level scheduling redundant or harmful — scheduler cpu cost can exceed its latency benefit on modern nvme. The none scheduler increasingly wins by default. Legacy tuning guidance predates the hardware shift.
