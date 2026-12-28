# Wave: entry 10074 (2026-12-26)

## 10074. Evaluation of evidence-gathering behavior in vision-language agents across five benchmarks, four unseen in training: agents commit to answers before gathering enough evidence even when their own stated belief allows several answers, because on the same turn a LUCKY GUESS earns the same outcome reward as a well-supported correct answer. Outcome-only reward is structurally blind to decision quality — it cannot distinguish calibrated commitment from premature guessing, so laziness is a reward-design artifact. Rewarding evidence-gathering while multiple answers remain possible, using exact training-time posteriors with no judge or reward model, improves all tested smaller models in all nine settings by a mean of 11.0-17.1 points. Answer accuracy on single episodes measures decisions and luck jointly; the confusion is worst exactly in the long-horizon settings where evidence costs the most. Training signal design determines whether agents learn to look before answering. https://arxiv.org/abs/2611.32884

- Grade: A
- Bucket: measurement-validity
