# Wave: entry 3128 (2026-12-26)

## 3128. context length through kv pressure degrades ttft far more than request rate at matched throughput: autoscaling on request rate measures the wrong demand dimension — controlled measurement — https://www.computer.org/csdl/proceedings-article/cloudcom/2026/463500a125/2lzk0YMFQsM

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The demand-metric correction: serving capacity consumption is token-weighted, not request-weighted — two workloads at identical request rates can differ multiples in actual load. Request-rate scaling policies are blind to the dominant capacity variable. Replicates the active-context plateau finding from the capacity-planning side: what matters is what is in flight.
