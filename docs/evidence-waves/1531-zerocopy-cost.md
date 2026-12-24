# Wave: entry 1531 (2026-12-24)

## 1531. zero-copy kv offloading costs 20x on pcie because computation repeatedly re-fetches across the link: buffered swap costs under 10 percent — osdi measurement — https://www.usenix.org/system/files/osdi26-luo.pdf
- Grade: A (peer-reviewed controlled measurement)
- Bucket: kv-offload. The offloading implementation decides everything: zero-copy direct access sounds optimal but costs 20x on PCIe because O(n^3) compute re-fetches across the link continuously — while buffered swapping with async transfer costs under 10%. NVLink-C2C halves the zero-copy penalty but doesn't eliminate it (2x). CPU-memory pooling for KV cache is a transfer-scheduling problem, not a capacity problem.
