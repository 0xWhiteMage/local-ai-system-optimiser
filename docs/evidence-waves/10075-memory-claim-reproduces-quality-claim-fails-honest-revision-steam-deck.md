# Wave: entry 10075 (2026-12-26)

## 10075. Self-corrected evaluation of permanent truncated-SVD compact training: the memory claim reproduces — 199.1x less training memory per layer at rank 32, and one full training step of a 70B-shaped model runs on a 16GB Steam Deck with 7.2GB parameter-plus-optimizer state against 1245GB for dense FP32 Adam — but the quality claim FAILS: fine-tuning SmolLM2-1.7B plateaus at loss 4.2-4.5 versus 1.29 dense at every rank from 32 to 256. Earlier versions attributed the gap to learning rate; controlled per-component tests refuted that. The v3 revision corrects the record publicly. Memory efficiency without convergence is not training capability: the consumer hardware CAN hold the optimization problem but the compressed representation cannot solve it — feasibility and reachability are different properties. Extreme memory compression of optimizer state is a demonstrated capability with an open quality gap, relevant evidence for consumer-scale training feasibility claims. Honest versioned self-correction of this kind is what promotion-grade evidence requires. https://arxiv.org/abs/2604.00733

- Grade: A
- Bucket: memory-hierarchy
