# Wave: entry 9757 (2026-12-26)

## 9757. Controlled measurement across 31 GPU experiments, seven open-weight models, 7,572 tool calls and 85,632 white-box attacks: when agents edit or delete prompt text mid-task and reuse the KV suffix cache, deleting malicious text does not erase its influence — hidden commands survive in the reused GPU cache behind clean text, succeeding 95.8% of the time on compressed models and rerouting 12.5% of active experts; text guards and injection classifiers miss these cache ghosts completely because clean and poisoned runs share identical visible text, while rule-based tool blockers miss 50-100% of subtle decoy redirects. Context editing is not context erasure: the KV cache is part of the security state, and any text-level audit is blind to what the model actually attends to. https://arxiv.org/abs/2612.36131

- Grade: A+
- Bucket: security-privacy
