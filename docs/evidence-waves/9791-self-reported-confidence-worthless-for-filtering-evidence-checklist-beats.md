# Wave: entry 9791 (2026-12-26)

## 9791. Controlled study of agentic vulnerability scanning across two open-weight LLMs on real confirmed RCE CVEs with replication: filtering findings by the model own self-reported confidence performs at chance — ROC-AUC 0.47-0.54 — while a checklist of concrete exploit evidence consistently outperforms it at 0.68-0.70 in all settings; aggressive non-neutral prompting (expert persona, assumption injection, needle framing) yields only modest model-dependent F1 improvements while increasing cost. Verbalized confidence carries no information about correctness in security-critical generation: any pipeline that gates on self-reported certainty is gating on noise. Confidence must be grounded in artifact-level evidence — did the output demonstrate the thing — not in how sure the model sounds. https://arxiv.org/abs/2612.35982

- Grade: A
- Bucket: correctness-validation
