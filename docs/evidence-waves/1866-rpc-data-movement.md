# Wave: entry 1866 (2026-12-25)

## 1866. data movement is 49 percent of ml serving rpc time under grpc: control-data path splitting cuts e2e by half because orchestration overhead dominates data cost — splitrpc measurement — https://doi.org/10.1145/3589974
- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The serving rpc bottleneck is copies and orchestration not wire speed: data movement halved the execution budget in conventional stacks. Relevant to distributed inference: api-layer overhead is a first-order cost at small models/short requests, invisible in large-model benchmarks. Kernel-bypass and userspace tcp deliver 3.5x throughput at scale — the kernel network stack is a measurable bottleneck for rpc-heavy serving exactly as it is for storage.
