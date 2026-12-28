# Wave: entry 10149 (2026-12-26)

## 10149. Red-team evaluation of agent attacks that completely avoid modifying the user prompt: implicitly manipulating the agent's reasoning trajectory and memory retrieval through trigger extraction, reasoning hijacking, and constraint tightening succeeds across models and scenarios. Prompt-integrity defenses are irrelevant to this class: the attack surface is the agent's internal processing — what it retrieves, how it chains reasoning — none of which appears in the user prompt that input validation guards. Agent security perimeter must cover the reasoning pipeline, not just the input boundary: memory contents and retrieval ordering are attacker-influenceable channels whenever any retrieved content is attacker-influenced. The attack sophistication migration continues — from prompt injection to pipeline manipulation — and defense evaluation must track the migration. Cross-model and cross-scenario transfer indicates the vulnerability is architectural: memory-and-reasoning agent design itself, not any specific model. https://arxiv.org/abs/2604.05549

- Grade: A-
- Bucket: security-privacy
