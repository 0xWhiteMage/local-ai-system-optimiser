# Wave: entry 4526 (2026-12-26)

## 4526. decode arithmetic intensity has fixed point at batch size 8 for bf16 weights and gqa group 8 where longer context raises intensity below but lowers it above making context effect batch-dependent — analysis — https://arxiv.org/html/2609.30854v1

- Grade: A- (analytical derivation)
- Bucket: serving. The batch-context interaction exact: batch 8 is the crossover where context length effect flips sign making optimization batch-and-context jointly determined — batch 8 is fixed point. Effect inverts. Joint optimization.
