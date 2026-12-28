# Wave: entry 10118 (2026-12-26)

## 10118. Clinical-agent audit on 228 matched cases: feeding a retrospective chart all at once leaks the physician's diagnostic trajectory — every repeat test already encodes what a clinician suspected and ordered. Models grading 227-228 of supplied charts show 479 of 494 autonomous-workup failures PRECEDING the grading stage: the capability measured by chart evaluation is almost entirely reading, not medicine. MedGemma 2 beats Gemma 4 on passive imaging F1 yet drops 30.7 points on autonomous workups — passive and active rankings invert. Blanket over-ordering is exposed by no-repeat controls: one frontier model orders potassium on 99.6 percent of controls. Row visibility misses 60 of 61 citation failures and final orders conceal earlier errors on 27 of 65 reversible pairs. Benchmark construction IS information leakage: the artifact of care contains the decision process of the clinician who produced it, so retrospective evaluation measures the recording system, not the agent. End-to-end audit — inquiry through verified execution — changes which models pass. https://arxiv.org/abs/2612.03266

- Grade: A
- Bucket: measurement-validity
