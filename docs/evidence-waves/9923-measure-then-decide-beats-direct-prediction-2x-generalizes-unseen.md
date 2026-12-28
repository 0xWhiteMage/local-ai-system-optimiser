# Wave: entry 9923 (2026-12-26)

## 9923. Controlled chart-reading benchmark with rule-labelled tasks and no price/ticker labels: small open VLMs fine-tuned to MEASURE — write down the price levels a rule needs while ordinary code applies the rule — reach setup macro-F1 of 0.78-0.83, versus 0.37-0.59 when fine-tuned to predict the decision label directly and 0.08-0.22 without fine-tuning. Without retraining, measure-then-decide readers handle 13 rules they were never trained on at mean macro-F1 0.90 on sealed tests. Decomposing perception from decision outperforms end-to-end decision training AND transfers: direct-label training learns the benchmark, while measurement training learns the measurable quantities the rules actually need. The architecture choice is worth more than the fine-tuning — a 2-10x effect dwarfing most model-size scaling, and it explains why end-to-end trained systems fail to generalize to rule variants. https://arxiv.org/abs/2612.40490

- Grade: A
- Bucket: correctness-validation
