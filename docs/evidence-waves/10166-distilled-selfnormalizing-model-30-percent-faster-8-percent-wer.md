# Wave: entry 10166 (2026-12-26)

## 10166. Multi-domain speech-recognition language modelling: knowledge distillation from pretrained domain experts into ONE student of the size of a single domain expert, matching teacher perplexities on each expert domain — compression without domain loss. Noise-contrastive-estimation loss makes the model self-normalized, enabling 30 percent faster first-pass decoding than naive full-softmax models, with more than 8 percent relative word-error-rate improvement over a large multi-domain 4-gram baseline. The normalisation computation — usually an assumed fixed cost — is removable through training-objective choice: inference cost is partly a training-decision artifact. Distillation here delivers compression AND speed AND accuracy simultaneously because the objective targets the inference-time computation structure, not just the weights. Deployment cost engineering belongs in training objective design: the 30 percent saving was free at inference because it was paid once in training. https://arxiv.org/abs/2612.39947

- Grade: B+
- Bucket: quantization-compression
