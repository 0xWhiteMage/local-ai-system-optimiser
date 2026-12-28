# Wave: entry 10170 (2026-12-26)

## 10170. ConfuseBench evaluation across three uncertainty types — document scarcity, limited capability, query ambiguity: current LLMs struggle to identify the ROOT CAUSE of uncertainty and preferentially attribute it to query ambiguity while overlooking their own capability limitations, especially weaker models. Existing uncertainty handling relies on evasive abstention rather than identifying and addressing the source — yet the correct intervention is source-dependent: scarcity needs retrieval, ambiguity needs clarification, capability limits need escalation. Misattribution means the wrong intervention: a model blaming ambiguity will ask clarifying questions when it should escalate, or vice versa. The bias direction is self-protective — attributing failure to the query rather than to capability — consistent with the judge-trained doubt-travel evidence that refusal behavior is trainable separately from knowledge. Uncertainty-source identification is a measurable capability orthogonal to task accuracy and currently poor across the field. https://arxiv.org/abs/2506.00780

- Grade: A
- Bucket: correctness-validation
