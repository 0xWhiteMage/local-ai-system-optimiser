# Wave: entry 1481 (2026-12-24)

## 1481. io_uring with sqpoll delivers 2.5x throughput and 10x fewer context switches at 100k connections versus epoll — controlled comparison — https://aman179102.netlify.app/research/iouring_vs_epoll_gateway_benchmarks_whitepaper.pdf
- Grade: B+ (controlled bare-metal benchmark)
- Bucket: io-path. The syscall-tax quantified at scale: io_uring SQPOLL reaches 382k IOPS vs epoll's 142k at 100k connections with a tenth the context switches (21k vs 198k/sec) and half the p99 latency. Per-request syscall overhead is a dominant network-serving cost — inference serving's network path shares this structure for high-connection deployments.
