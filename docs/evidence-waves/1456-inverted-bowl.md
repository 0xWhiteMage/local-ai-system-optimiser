# Wave: entry 1456 (2026-12-24)

## 1456. input-output correlation inverts at long contexts: median output drops over 60 percent from peak for very long dense-model prompts — fine-grained production measurement — https://arxiv.org/pdf/2607.19349
- Grade: A- (large-scale production workload characterization)
- Bucket: workload-characterization. The inverted-bowl input-output relation: median output length peaks at moderate inputs (1.5-2K tokens) then drops 60%+ for very long inputs in dense models — long-context prompts yield short answers. Workload-aware memory planning: long-input requests are NOT long-output requests. Input length doesn't predict output length the way simple correlation assumptions suggest.
