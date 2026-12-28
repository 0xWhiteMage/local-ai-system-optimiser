# Wave: entry 10157 (2026-12-26)

## 10157. Training-free test-time scaling for GUI grounding across four frozen backbones 7B-32B plus proprietary APIs: foveated coordinate-driven resampling improves accuracy up to 18.47 points on ScreenSpot-Pro (76.79 percent on Qwen3-VL-32B) without any fine-tuning — width exploration clusters sampled clicks into candidate regions, density warping magnifies local rows and columns while preserving full-screen context, and a consistency gate regulates refinement depth. The frozen model already contained the grounding capability; single-pass prediction failed from region-level ambiguity and fine-grained click imprecision, not missing knowledge. Test-time inference structure recovered what training-centric scaling assumes requires parameter updates: naive crop-and-zoom loses distant context, but coordinate-prior-guided warping keeps it. Inference-time compute allocation is an accuracy lever orthogonal to model scale — and it is free of retraining cost, making it the first lever to exhaust before scaling decisions. https://arxiv.org/abs/2612.05094

- Grade: A
- Bucket: measurement-validity
