# Wave: entry 5344 (2026-12-26)

## 5344. mmap model loading on gb10 takes 8 minutes 41 seconds versus 1 minute 28 eager for an 80b model in vllm a 6x penalty making mmap actively harmful on this platform — user measurement nvidia forum — https://forums.developer.nvidia.com/t/very-slow-mmap-on-dgx-spark-that-affects-model-loading-questions-to-nvidia/349886

- Grade: B+ (reproducible user measurement, multiple confirmations)
- Bucket: gb10. HIGH VALUE the gb10 mmap inversion: unlike generic linux mmap is pathologically slow on gb10 making eager loading the correct platform default — measured replicated. platform specific loading guidance warranted.
