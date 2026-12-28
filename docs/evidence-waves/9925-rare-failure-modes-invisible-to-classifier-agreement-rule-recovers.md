# Wave: entry 9925 (2026-12-26)

## 9925. Field-report analysis across about 1.5 million cleaned medical-device and aircraft service reports: a fine-tuned classifier seldom assigns codes of rare failure modes at all — they are below its effective resolution — while an LLM given the code list names rare codes without training but over-places them broadly. An agreement rule (rare code placed only when it is the classifier top-five rare candidate AND an uninformed LLM independently names it) places 1.4-2.4x as many rare codes correctly with no more false placements, using LLM calls on only 0.65-3.7 percent of reports. Rare-event detection is structurally invisible to frequency-trained classifiers: the rarest — often most safety-critical — failure modes are exactly where the measurement system is blind, and single-model audit pipelines cannot fix blindness with more of the same model. Cross-mechanism agreement gates recover rare-event measurement at 1-4 percent of full-scan cost. https://arxiv.org/abs/2612.40128

- Grade: A-
- Bucket: measurement-validity
