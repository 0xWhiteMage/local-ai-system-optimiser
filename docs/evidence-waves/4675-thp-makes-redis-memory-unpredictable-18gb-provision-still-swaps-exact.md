# Wave: entry 4675 (2026-12-26)

## 4675. huge pages make redis memory consumption unpredictable because usage depends on fragmentation-dependent promotion with 1.5x over-provisioning still causing swaps negating the in-memory caching benefit — measurement — https://www.usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: linux-memory. The thp capacity-planning destruction: memory usage becomes fragmentation-dependent not workload-dependent making provisioning impossible and over-provisioned systems still swap — unpredictable usage. capacity planning void. thp negative hardened.
