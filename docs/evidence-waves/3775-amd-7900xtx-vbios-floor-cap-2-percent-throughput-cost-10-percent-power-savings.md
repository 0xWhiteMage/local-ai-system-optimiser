# Wave: entry 3775 (2026-12-26)

## 3775. radeon 7900 xtx at its vbios floor power cap of 272w loses only 2.2 percent throughput for 9.9 percent board power and 8c junction temperature: conservative caps are nearly free — measurement — https://github.com/szafranski/rx7900xtx-qwen3.8-27b-tuning/

- Grade: C+ (controlled measurement with soak)
- Bucket: amdmem. Operator evidence on amd power capping: the vbios-accepted floor cap captures most available savings at minimal cost — beyond-floor values are rejected by the card so the safe operating envelope is self-limiting. Energy per token falls 7.9 percent with perplexity identical over a 30-minute soak. Power caps bounded by hardware floors are low-risk but savings are bounded too.
