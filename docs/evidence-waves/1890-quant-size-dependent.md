# Wave: entry 1890 (2026-12-25)

## 1890. quantization quality loss is model-size and task-difficulty dependent: up to 92 percent humaneval drop on 13b models while 70b chat stays near-lossless — smaller models are structurally more vulnerable — systematic characterization — https://arxiv.org/pdf/2508.16712v1
- Grade: A- (systematic multi-model measurement)
- Bucket: model-runtime. Why quantization advice cannot be universal: the same format is near-free on a 70b chat model and catastrophic on a 13b coding model. Quality loss concentrates in hard reasoning tasks — benchmarks on easy qa systematically understate the damage. The right quantization is a joint function of model size, task mix, and format — three-way hardware dependence again.
