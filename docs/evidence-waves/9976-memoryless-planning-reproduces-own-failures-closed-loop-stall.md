# Wave: entry 9976 (2026-12-26)

## 9976. Latent world-model planning failure analysis: the Markovian memoryless objective measures only predicted distance to goal and keeps no record of what the controller already tried — so when model mismatch or non-convex latent geometry prevents progress, replanning from nearly the same state minimizes the same cost and REPRODUCES THE FAILED ACTIONS, trapping the controller in a closed-loop limit cycle. The failure is invisible to the objective itself: each individual plan is locally optimal while the loop is globally stuck, so per-step optimality measures certify the system precisely while it accomplishes nothing. Execution-conditioned planning — remembering stalled states and reweighting unfinished components — breaks the cycle. Memoryless optimality is structurally insufficient in imperfect models: correctness requires state about the controller own history, not just the world. A general constraint on agent evaluation: per-decision quality measures cannot detect closed-loop stall. https://arxiv.org/abs/2612.37206

- Grade: A-
- Bucket: correctness-validation
