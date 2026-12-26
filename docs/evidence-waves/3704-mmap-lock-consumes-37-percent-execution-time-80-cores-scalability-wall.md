# Wave: entry 3704 (2026-12-26)

## 3704. the mmap read-write lock consumes 37.4 percent of total execution time at 80 cores with linux mmap failing to scale beyond 8 threads: the address-space lock is the multicore memory bottleneck — measurement — https://files.usenix.org/s3fs-public/cdn/atc20-papagiannis.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap-lock scalability wall quantified: even read-side locking serializes cache-line access across cores so memory-mapped workloads hit a kernel bottleneck before hardware limits — mmap-based model loading contends with itself. Scalable design yields 6.6x iops improvement. The bottleneck is architectural not incidental.
