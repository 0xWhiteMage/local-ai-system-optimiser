# Wave: entry 9610 (2026-12-26)

## 9610. Audit of a production multi-step LLM pipeline with fault injection: automated gates between steps catch form and existence faults well (629 of 691 injected) but two finished reports that passed every blocking gate contained 46 confirmed errors when audited, 17 serious enough to change reader decisions — gates mostly fire on missing or malformed items, not wrong content, so an all-green run is easily misread as a run whose conclusions hold. Pipeline health checks validate structure, not substance; pass rates measure gate coverage of form, not correctness of output. https://arxiv.org/abs/2612.40769

- Grade: A
- Bucket: correctness-validation
