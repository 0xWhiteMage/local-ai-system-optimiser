# Wave: entry 1520 (2026-12-24)

## 1520. nvme ssds need 100-plus outstanding ios per device for decent throughput and 3000 across an array to saturate: synchronous access yields only 10k iops — vldb measurement — https://www.vldb.org/pvldb/vol16/p2090-haas.pdf
- Grade: A (peer-reviewed systematic measurement)
- Bucket: io-path. Flash parallelism is mandatory not optional: random-read latency ~100us means synchronous IO caps at 10k IOPS/40MB/s — full array throughput needs thousands of concurrent requests. Model-loading IO that reads sequentially-and-synchronously leaves the SSD 95% idle: load-time is an IO-parallelism problem as much as a bandwidth one.
