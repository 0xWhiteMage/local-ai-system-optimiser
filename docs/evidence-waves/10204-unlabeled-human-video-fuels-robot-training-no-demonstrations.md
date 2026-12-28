# Wave: entry 10204 (2026-12-26)

## 10204. Semi-supervised inverse-dynamics approach to the robot-data bottleneck: human videos are diverse and scalable but lack the action labels robot policies need, and inverse dynamics models trained only on robot data fail on humans from the embodiment gap. Co-training on robot actions plus pseudo-actions generated for unlabeled human videos produces predictions closer to tracker-measured ground truth than robot-only training, outperforming latent-action and visual-SLAM baselines; replaying predicted actions on a real robot reproduces demonstrated tasks. A flow-based policy trained ONLY on IDM-labeled human videos — zero robot demonstrations — achieves real-world bimanual performance approaching a policy fine-tuned on robot demonstrations. The data bottleneck is a labeling bottleneck: unlabeled video is abundant, and the labeling machinery can bootstrap itself from limited robot data. Data-scaling economics inversion: the expensive resource (robot demonstrations) is only needed to seed the labeler, not to scale training — marginal training data becomes nearly free. https://arxiv.org/abs/2612.40520

- Grade: A
- Bucket: correctness-validation
