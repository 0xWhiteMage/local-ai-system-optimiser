# Wave: entry 2014 (2026-12-25)

## 2014. thp khugepaged interference causes multi-second application hiccups: up to 4.7 second stalls observed — latency-sensitive application evidence — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203
- Grade: A (peer-reviewed measurement)
- Bucket: memory-hugepages. The tail-latency mechanism behind database vendor guidance quantified: background promotion itself stalls applications for seconds — not allocation-time cost but asynchronous kernel thread interference. For inference serving, a 4.7s stall is a timeout-class event. Explains why the harm is invisible in throughput benchmarks but catastrophic in production tails.
