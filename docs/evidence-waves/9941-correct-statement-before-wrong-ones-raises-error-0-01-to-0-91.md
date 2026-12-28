# Wave: entry 9941 (2026-12-26)

## 9941. Exact-probability measurement of error repetition in open-weight models up to 72B with errors inserted into chat histories: after four identical wrong answers in table lookup, Qwen2.5 and Gemma-3 models of 7B and larger repeat the error with probability near 0.9 or above. Order effects dominate: a correct answer before the wrong ones lowers error, but a correct user STATEMENT before wrong answers can RAISE error probability from 0.010 to 0.91 in Qwen2.5-72B — a hundredfold amplification from presentation form alone. Models ignore a single wrong answer after correct ones but follow two or three agreeing wrong answers, a threshold set more by task than by size. Context-error dynamics are non-monotonic and presentation-dependent: the same content functions differently as statement versus answer, so conversation-history hygiene rules derived from intuition are unreliable. Correcting or deleting wrong answers removes most later error — context editing works, but only if the form-and-order effects are understood. https://arxiv.org/abs/2612.35787

- Grade: A
- Bucket: correctness-validation
