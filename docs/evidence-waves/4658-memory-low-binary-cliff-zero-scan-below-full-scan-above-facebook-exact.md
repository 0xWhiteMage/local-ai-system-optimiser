# Wave: entry 4658 (2026-12-26)

## 4658. memory low protection is binary with zero pages scanned below the threshold then the full lru scanned one byte above forcing a kernel patch for proportional reclaim after production harm at facebook — upstream evidence — https://lkml.iu.edu/hypermail/linux/kernel/1901.2/07501.html

- Grade: A (upstream patch evidence, Facebook production)
- Bucket: linux-memory. The memory low cliff: protection is binary not gradual making ballpark thresholds dangerous because crossing by one byte removes all protection — binary cliff. production-harmed. proportional fixed.
