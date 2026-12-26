# Wave: entry 5063 (2026-12-26)

## 5063. mlx models without wired memory decode 40x slow even when capacity is sufficient because unwired pages are compressor-vulnerable making memory wiring binary-critical — measurement — https://github.com/osaurus-ai/vmlx-swift/issues/418

- Grade: B+ (controlled measurement with vm_stat)
- Bucket: apple. The wiring criticality exact: unwired model memory is 40x slow regardless of free capacity making wired limits the single most important apple inference configuration — macgpu validation hardened.
