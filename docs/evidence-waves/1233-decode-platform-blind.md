# Wave: entry 1233 (2026-12-24)

## 1233. decode does not see the platform: gen4-ddr4 versus gen5-ddr5 tie on single-stream decode; upgrade declined — puretensor platform study — https://puretensor.ai/papers/PT-R-2026-033_Decode_Does_Not_See_The_Platform_v1.0.pdf
- Grade: B+ (controlled simultaneous dual-node comparison, model/driver/parallel-width fixed)
- Bucket: platform-generation. Controlled same-GPU platform comparison: single-stream decode tied at 42.3 vs 41.7 tok/s across PCIe Gen4/DDR4 and Gen5/DDR5 hosts — prefill-shaped phases lose 7-13% but steady decode never differs. Eager NCCL all-reduce costs 50us on the old platform versus 8.9us — but captured in CUDA graphs it's 12.6us, and serving never runs eager. The authors declined a $16,000+ memory upgrade on the evidence: decode is platform-blind within reason.
