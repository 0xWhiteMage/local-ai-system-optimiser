# Wave: entry 10136 (2026-12-26)

## 10136. Closed-loop simulation design for real-time omni agents: the virtual clock separates the time a model takes to COMPUTE an action from the time that action takes in the INTERACTION — letting offline models generate full-duplex demonstrations in which callers interrupt speech or revise requests mid-operation, with trajectories preserving the timing needed to construct training examples from what the agent could observe at each decision. Real-time training data cannot be collected in real time at scale: the compute-latency confound means any live collection entangles model speed with interaction dynamics, and post-hoc replay loses the information state at each decision point. Timing is data: what the agent could observe when it decided is the supervisory signal, and trajectories without timing structure cannot train interruption handling because the counterfactual — what was observable — is unrecoverable. Closed-loop evaluation infrastructure is the bottleneck for real-time agent capability, matching the closed-loop-RL evidence from desktop control. https://arxiv.org/abs/2612.40251

- Grade: A-
- Bucket: correctness-validation
