# Wave: entry 3542 (2026-12-26)

## 3542. a persistent cuda context alone raises gpu idle power 26-66 watts with sm clocks jumping to near-maximum while vram allocation itself is power-neutral: the parking cost is context residency not memory capacity — measurement — https://arxiv.org/abs/2605.23918

- Grade: B+ (controlled measurement)
- Bucket: energy. The model-parking cost decomposed: keeping a model loaded costs power through the active context not the memory it occupies — clocks boost and stay boosted on an idle gpu. Always-on deployment pays a continuous tax proportional to nothing but context existence. Idle-capacity planning should count context residency not vram.
