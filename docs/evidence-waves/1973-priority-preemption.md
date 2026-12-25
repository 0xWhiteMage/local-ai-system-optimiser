# Wave: entry 1973 (2026-12-25)

## 1973. priority-oblivious serving fails slos even at low load: run-to-completion scheduling means long batch jobs block interactive requests — preemption reduces ttft up to 101x — mixed-workload measurement — https://dl.acm.org/doi/10.1145/3721146.3721956
- Grade: A- (controlled measurement)
- Bucket: serving-reliability. The mixed-workload serving problem quantified: without priority-aware preemption, interactive latency is hostage to whatever batch work is running — even at low aggregate load. Scheduler design inside the engine dominates the latency outcome again. For single-user workstations the analogue is background jobs competing with interactive use: priority separation matters more than raw capacity.
