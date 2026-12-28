# Wave: entry 9945 (2026-12-26)

## 9945. Vision-language hallucination mechanism analysis: errors persist even when attention concentrates on relevant visual regions — visual tokens within those regions provide conflicting evidence, with a substantial share favoring competing answers over the correct one. Tokens favoring correct answers support either directly or INDIRECTLY by suppressing competing answers, and these inhibitory support tokens are markedly lower in hallucinated answers despite substantial remaining direct support. Correctness requires suppression of alternatives, not just support for the answer: attention metrics measuring where the model looks miss the mechanism — the model can look at the right place, extract adequate direct evidence, and still hallucinate because the inhibitory pathway failed. Attention-based hallucination detection and intervention target the wrong mechanism when they measure only focus location; the answer-competition structure inside the attended region determines correctness. https://arxiv.org/abs/2612.40377

- Grade: A-
- Bucket: correctness-validation
