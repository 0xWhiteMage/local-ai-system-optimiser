# Wave: entry 1996 (2026-12-25)

## 1996. power caps do bind at serving scale: inference throughput scales 780 to 2191 tok/s across 200-700w on h100 — reconciling the batch-1 inertness evidence — controlled power sweep — https://arxiv.org/pdf/2603.16164
- Grade: A- (controlled power sweep across three accelerators)
- Bucket: gpu-power. The reconciliation the ledger needed: power caps are inert at batch-1 decode (draw never reaches the cap) but bind hard at serving concurrency where the gpu actually approaches its power limit — nearly 3x throughput spread across the cap range. The batch-1 evidence and the datacenter evidence are both correct; the variable is utilization. Power-cap configuration is therefore a concurrency question: single-user interactive hosts are unaffected, multi-tenant serving hosts are strongly affected. Hardware-and-workload dependent, again.
