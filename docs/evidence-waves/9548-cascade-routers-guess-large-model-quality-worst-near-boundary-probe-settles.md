# Wave: entry 9548 (2026-12-26)

## 9548. LLM cascade routing analysis: routers decide escalation from the small model output alone, so they must guess how the large model would have done — and the guess is worst exactly near the decision boundary where routing matters most; a cheap teacher-forced scoring pass of the small answer on the large model, without generating, often settles the decision, and the Bayes-optimal policy probes exactly when the value of information exceeds probe cost. Routing quality is information-limited, not classifier-limited — better router training cannot fix what the small model cannot see. https://arxiv.org/abs/2612.21516

- Grade: A-
- Bucket: measurement-validity
