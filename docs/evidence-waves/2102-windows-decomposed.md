# Wave: entry 2102 (2026-12-25)

## 2102. windows inference deficit decomposed: linux userland on the same wddm driver recovers half the gap — 47.3 versus 70.2 tok/s — the remainder is driver-layer — controlled three-way — https://github.com/ggml-org/llama.cpp/issues/28196
- Grade: A- (controlled three-way comparison isolating layers)
- Bucket: platform-os. The windows penalty split precisely: half sits in the windows-side runtime path, half in wddm itself. Also documents 86-89% linux figures on strix halo windows. And sm_120 mtp appears architecturally capped regardless of os. The os-choice recommendation is now measurement-backed rather than tribal: linux inference is faster on identical hardware, by a quantifiable layer-attributed margin.
