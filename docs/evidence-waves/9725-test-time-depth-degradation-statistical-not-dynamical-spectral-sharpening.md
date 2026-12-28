# Wave: entry 9725 (2026-12-26)

## 9725. Analysis of looped transformers: running extra loops at test time degrades accuracy beyond trained depth, a failure usually blamed on unstable recurrent dynamics — but the cause is statistical: multi-loop training breaks benign overfitting through a first-order shared-Gram penalty on weak tail directions (spectral sharpening), so even a perfectly stable looped model overthinks as test depth grows. Test-time compute failures can originate in training statistics rather than inference dynamics: the degradation mechanism determines whether inference-time mitigation can help at all, and stability analysis alone cannot explain or fix overthinking. https://arxiv.org/abs/2612.33405

- Grade: A-
- Bucket: measurement-validity
