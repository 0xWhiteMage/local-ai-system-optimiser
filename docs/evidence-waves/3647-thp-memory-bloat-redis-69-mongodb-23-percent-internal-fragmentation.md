# Wave: entry 3647 (2026-12-26)

## 3647. hugepage promotion causes redis to use 69 percent more memory and mongodb 23 percent more because sparsely-utilized hugepages must be fully reserved: memory usage becomes unpredictable and provisioning-dependent — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-bloat magnitude documented: internal fragmentation means partial use costs full pages — capacity planning becomes impossible because memory use depends on fragmentation state. Over-provisioning 1.5x still swaps negating caching benefits. The bloat is fundamental to greedy promotion not implementation detail.
