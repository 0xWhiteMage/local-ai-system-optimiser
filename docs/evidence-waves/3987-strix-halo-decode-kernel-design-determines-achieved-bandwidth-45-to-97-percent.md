# Wave: entry 3987 (2026-12-26)

## 3987. decode kernel design alone determines achieved memory bandwidth on strix halo: lane-strided iteration lifts matvec from 45 to 97 percent of peak bandwidth a 2.37x gain on identical hardware — measurement — https://papers.hanzo.ai/pdfs/hanzo-rocm-inference.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The kernel-bandwidth gap quantified: achieving peak memory bandwidth is a software accomplishment not a hardware given — most kernels leave half the theoretical bandwidth unrealized making kernel quality the decode bottleneck. Reported hardware bandwidth is not what kernels achieve. Decode optimization is iteration-pattern engineering.
