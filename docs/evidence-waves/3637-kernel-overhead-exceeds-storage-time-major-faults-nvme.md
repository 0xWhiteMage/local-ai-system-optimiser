# Wave: entry 3637 (2026-12-26)

## 3637. kernel overhead from page table walks swap cache lookups and block-layer bookkeeping frequently exceeds disk io time in major faults on modern nvme: the bottleneck is software not storage — measurement — https://doi.org/10.1109/ispass69572.2026.00022

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The storage-not-at-fault inversion documented: fast storage exposes kernel path costs that slow storage hid — upgrading storage without fixing the kernel wastes the investment. Readahead amplifies latency unpredictably. Memory-system performance is kernel-software-bound on modern hardware.
