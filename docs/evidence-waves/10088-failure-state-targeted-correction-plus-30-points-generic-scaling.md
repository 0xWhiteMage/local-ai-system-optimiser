# Wave: entry 10088 (2026-12-26)

## 10088. Failure-driven post-training measurement for vision-language-action policies: agents diagnosing recurring failure modes in failed rollouts and generating corrective trajectories starting FROM FAILURE STATES raise success by 8.4-10.2 points on two simulation suites, 30.0 points on three RoboCasa tasks, and to over 90 percent on three long-horizon real-world tasks — replacing human demonstrations entirely. Correction value concentrates at failure states: generic data scaling distributes training uniformly while the deployable improvement lives exactly where the policy breaks. Trajectories with high flow-matching loss under the base model must be FILTERED OUT — not all corrective data helps, and the base model itself identifies which corrections are learnable. Failure localization determines intervention value: the same training budget aimed at aggregate behavior versus aimed at observed failure states differs by an order of magnitude in outcome, consistent with the topology-determined failure-impact evidence in workflow systems. https://arxiv.org/abs/2611.17394

- Grade: A-
- Bucket: correctness-validation
