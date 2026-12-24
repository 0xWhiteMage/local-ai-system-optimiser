# Wave: entry 1291 (2026-12-24)

## 1291. gb10 explicit copy bandwidth only 20.7 gb/s pinned — far below stream bandwidth on unified memory — early lessons characterization — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost172s2-file2.pdf
- Grade: B+ (controlled measurement, SC poster)
- Bucket: gb10-bandwidth. Surprising GB10 copy-path finding: pinned CUDA host-to-device copies run at only 20.7 GB/s — an order of magnitude below the ~235 GB/s streaming bandwidth the same memory system sustains for kernel access. On unified memory, explicit copies are the slow path: zero-copy or kernel-resident access patterns are essential, transfer-style programming is penalized.
