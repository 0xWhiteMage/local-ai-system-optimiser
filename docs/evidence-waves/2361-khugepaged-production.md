# Wave: entry 2361 (2026-12-25)

## 2361. khugepaged cpu consumption caused unresponsive production servers: real-world helix deployment — industry experience documented — https://dl.acm.org/doi/epdf/10.1145/3173162.3173203
- Grade: A- (documented production incident)
- Bucket: memory-management. Production validation of the khugepaged pathology: real customer-facing servers froze despite adequate memory — the daemon itself was the load. Not a theoretical concern: thp's background machinery has caused production outages. Evidence line for the thp-conservative posture extends beyond performance into reliability.
