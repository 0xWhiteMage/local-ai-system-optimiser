# Wave: entry 9967 (2026-12-26)

## 9967. Controlled WSD-schedule analysis with loss and gradient noise held fixed: whether learning-rate cooldown helps is decided by the optimizer alone — SGD steps shrink proportionally to gradient as the iterate approaches a minimizer, so constant-rate SGD converges geometrically under multiplicative noise and the constant rate is optimal for single coordinates, while sign or normalized steps have fixed length so the rate MUST decay or the loss floors proportional to eta-squared. Schedule efficacy is not a loss-landscape property: the same loss and noise yield opposite optimal schedules under different optimizer normalization, so transfer of schedule wisdom across optimizer families is invalid by construction. Published cooldown results are conditional on optimizer choice in a way the literature rarely controls — a measurement-validity constraint on training-recipe evidence. https://arxiv.org/abs/2607.12360

- Grade: A
- Bucket: measurement-validity
