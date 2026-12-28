# Wave: entry 10219 (2026-12-26)

## 10219. Analysis of dense micro-feedback heuristics in long-horizon interactive learning — LLM agents, recommenders, dialogue: the objective that matters arrives after a long horizon, but sparse macro rewards make credit assignment hard, so recent work adds dense micro feedback. This study identifies the CONDITIONS under which micro feedback actually improves the macro objective — because imperfect micro signals can mislead as easily as guide — and proposes a principled method leveraging rich-but-imperfect micro feedback so the overall gradient improves macro-level performance. Micro feedback is not free supervision: its value is conditional on alignment with the macro objective, and the alignment is a measurable, designable property rather than an assumption. Dense-reward engineering in agent training usually assumes helpfulness; this establishes that the assumption is testable and sometimes false. Reward shaping discipline: measure the micro-macro gradient alignment before adopting the shaping, because misaligned dense rewards optimize the wrong thing faster. https://arxiv.org/abs/2612.40148

- Grade: A
- Bucket: correctness-validation
