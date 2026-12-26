# Wave: entry 4628 (2026-12-26)

## 4628. mmap-based cuda uploads run at only 1 gb/s from a 7 gb/s ssd because single-threaded page faulting serializes io while posix fadvise sequential doubles readahead and multithreaded faulting reaches 5 gb/s — upstream measurement — https://github.com/pytorch/pytorch/pull/117805

- Grade: A- (upstream commit measurement, PyTorch)
- Bucket: linux-memory. The mmap single-thread penalty exact: page-fault-driven loading is inherently serialized reaching only 14 percent of device bandwidth making threading or explicit reads necessary — 1 of 7 gb/s. Faults serialize. Readahead helps.
