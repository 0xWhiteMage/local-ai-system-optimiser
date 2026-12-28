# Wave: entry 10089 (2026-12-26)

## 10089. Mechanistic analysis of why augmentation magnitude matters in contrastive learning: downstream benefit comes mainly from SEPARATING different classes rather than gathering same-class nodes — perfect alignment drawing all intra-class samples together cannot explain the success of contrastive learning and is actively counterproductive. The field-level narrative about the mechanism was inverted: practitioners optimizing for tighter positive-pair alignment optimize against the actual benefit channel. Correctly attributing the mechanism changes the design guidance — augmentation should be tuned for class-separation structure rather than positive-pair collapse. Generalizable measurement lesson: when a technique works for reasons other than the theory that motivated it, optimization pressure applied to the theoretical mechanism degrades the real one — mechanism verification is not academic hygiene but the difference between improving and destroying the effect. Widely accepted intuitive mechanisms in optimisation deserve the same scrutiny as benchmark numbers. https://arxiv.org/abs/2310.03977

- Grade: A-
- Bucket: measurement-validity
