# Wave: entry 2784 (2026-12-26)

## 2784. dual-column tensor parallelism beats both ep and classic tp 1.3-2x across all batch sizes on blackwell: communication layout matters more than parallelism class — nvfp4 moe measurement — https://arxiv.org/abs/2612.16928

- Grade: B+ (systems measurement)
- Bucket: serving-moe. The parallelism taxonomy dissolved: a third layout beats both established modes at every batch size, meaning the ep-versus-tp debate was optimizing within a local optimum. Communication schedule design dominates the class choice — the serving literature's framing was wrong, not just its answer.
