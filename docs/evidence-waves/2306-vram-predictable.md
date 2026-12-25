# Wave: entry 2306 (2026-12-25)

## 2306. vram memory arithmetic is predictable to 0.03 gib median error: weights plus kv plus recurrent state plus measured runtime overhead — validated across 82 measurements — https://gomodel.ai/vram-calculator/methodology
- Grade: A- (validated predictive model)
- Bucket: methodology. Capacity planning can be calculation: a four-component formula predicts measured peaks within half a gib on essentially all configurations. The runtime-overhead component is the only empirically-mesured fudge — everything else is exact from file metadata. Validates careful capacity arithmetic and the exactness of the kv-wall accounting.
