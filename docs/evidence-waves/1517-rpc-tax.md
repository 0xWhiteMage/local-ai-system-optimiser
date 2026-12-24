# Wave: entry 1517 (2026-12-24)

## 1517. the rpc tax grew from 2.3 to 39 percent of inference latency as accelerators got faster: grpc fixed overheads dominate shrinking execution times — splitrpc analysis — https://dl.acm.org/doi/10.1145/3589974
- Grade: A (peer-reviewed systematic measurement)
- Bucket: serving-overhead. Amortization in reverse: as GPU execution fell from 47ms to 2.5ms, the fixed ~980us gRPC tax grew from 2.3% to 39% of end-to-end latency. Serving-stack overhead is now the dominant term for accelerated inference — optimizing the model while ignoring the transport optimizes the smaller half.
