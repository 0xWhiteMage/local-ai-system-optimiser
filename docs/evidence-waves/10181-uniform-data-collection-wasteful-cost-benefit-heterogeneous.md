# Wave: entry 10181 (2026-12-26)

## 10181. Budget-aware data-mixture allocation for iterative robot-policy hill climbing: demonstrations differ substantially in collection cost — simulation versus real world, demonstrator proficiency — and tasks improve at different rates plateauing at different levels, so uniform collection across sources is structurally inefficient. The objective: meet all task-specific success targets at lowest cumulative collection cost. A surrogate model predicts how candidate demonstration mixtures affect per-task success rates, and the mixture adapts over successive hill-climbing steps under per-step budget constraints. Data collection is a cost-benefit allocation problem, not a volume problem: the marginal dollar should go where predicted learning benefit per unit cost is highest, which shifts as tasks plateau. Matches the dynamic-training-data-value evidence — data value is state-dependent, and static mixtures waste budget precisely when some tasks are saturated and others starved. Hill-climbing pipelines should budget by predicted marginal utility, not by availability. https://arxiv.org/abs/2612.39999

- Grade: A
- Bucket: measurement-validity
