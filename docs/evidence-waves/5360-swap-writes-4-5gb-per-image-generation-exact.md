# Wave: entry 5360 (2026-12-26)

## 5360. a single image generation with swapping writes 4.57gb to nvme because the model working set exceeds memory making swap an ssd endurance hazard under inference — measurement — https://habr.com/ru/articles/1083516/

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The swap write amplification: inference driven swapping writes gigabytes per request making swap deadly for ssds under memory pressure — measured. validates compressed memory preference.
