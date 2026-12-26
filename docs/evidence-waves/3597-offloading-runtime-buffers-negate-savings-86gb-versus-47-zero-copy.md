# Wave: entry 3597 (2026-12-26)

## 3597. existing kv offload systems still consume 74-88gb gpu memory because runtime buffers for cache movement negate the offloading: zero-copy direct attention on cpu-resident memory uses only 47gb — measurement — https://www.usenix.org/system/files/osdi26-luo.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The offload-buffer paradox documented: transferring kv through bounce buffers costs almost as much gpu memory as keeping it resident — the memory saving is consumed by the mechanism meant to create it. Zero-copy architectures recover 43 percent. Offload effectiveness is implementation-architecture-dependent not concept-guaranteed.
