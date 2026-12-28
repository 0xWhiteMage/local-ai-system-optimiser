# Wave: entry 9950 (2026-12-26)

## 9950. Chart-digitization measurement across five VLMs on 175 real figure panels and 300 synthetic charts with exhaustive verifiable ground truth: on dense scatter plots the share of extracted points matching real markers is LOWER late in the output than early for every model, persisting after controlling for annotation completeness. Reversing emission order changes where precision falls, and mirroring synthetic charts — moving the same content from end to start — shifts the precision loss with it: grounding decay is a function of output POSITION, not chart region or content. Long grounded outputs degrade as they grow: the model loses the image as generation proceeds, so extraction accuracy measured on short outputs overstates long-extraction fidelity, and benchmarks with few items per image cannot see the decay. Position-controlled evaluation is required for any long-grounded-output task — a structural validity constraint invisible in aggregate accuracy. https://arxiv.org/abs/2611.35166

- Grade: A
- Bucket: measurement-validity
