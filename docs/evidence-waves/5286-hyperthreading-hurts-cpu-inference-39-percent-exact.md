# Wave: entry 5286 (2026-12-26)

## 5286. using all 16 hyperthreaded logical cores decodes at 11.6 versus 16.2 tokens per second with 8 physical cores making hyperthreading harmful for cpu inference — measurement — https://www.nobodywho.ai/posts/threadcounts-for-cpu-inference/

- Grade: B+ (controlled measurement)
- Bucket: linux-cpu. The hyperthreading penalty for inference: smt siblings compete for execution resources making physical core count optimal — measured replicated. smt validation hardened.
