# Wave: entry 1482 (2026-12-24)

## 1482. io_uring batching is where the benefit lives: non-batched io_uring barely differs from epoll while batched submission delivers 40 percent throughput — comparative analysis — https://hdl.handle.net/10012/22836
- Grade: B+ (controlled comparison)
- Bucket: io-path. io_uring's advantage is batching not the API itself: non-batched io_uring performs near epoll, while batched submission delivers up to 40% higher throughput. Async IO performance comes from amortizing syscall crossings — the mechanism mirrors GPU kernel-launch amortization: crossing boundaries is the cost, batching is the universal fix.
