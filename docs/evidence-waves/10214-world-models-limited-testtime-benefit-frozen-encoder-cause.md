# Wave: entry 10214 (2026-12-26)

## 10214. Analysis of why world-action models report limited benefit from imagining the future at test time: the limitation stems from two design choices — frozen encoders whose representations are not shaped by prediction, and action-conditioned predictors which restrict imagination to outcomes of candidate actions. End-to-end latent world-action modeling jointly learning encoder, action-unconditioned predictor and policy shows explicit future prediction SIGNIFICANTLY improves closed-loop control across 40 manipulation tasks when representations are control-relevant. Two causes of feature collapse in flow-matching latent prediction identified and addressed. Negative results in the world-model literature are architecture artifacts: the imagination step appears useless because the representation was never shaped by the prediction objective — frozen encoders preserve features optimized for reconstruction, not control. Component-freezing decisions made for convenience silently determine what the system can benefit from; unfreezing is sometimes the intervention. https://arxiv.org/abs/2612.40588

- Grade: A
- Bucket: correctness-validation
