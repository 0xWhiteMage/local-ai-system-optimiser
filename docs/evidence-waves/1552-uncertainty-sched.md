# Wave: entry 1552 (2026-12-24)

## 1552. uncertainty-aware length prediction beats point prediction under load spikes: distribution-aware scheduling degrades only 3.68x versus 6-8.5x for alternatives when load triples — mlsys evaluation — https://proceedings.mlr.press/v306/zheng26ae.html
- Grade: A (peer-reviewed systematic evaluation)
- Bucket: serving-scheduling. Scheduler robustness under load: modeling output-length distributions rather than point estimates halves latency again (4.73x vs FCFS) and crucially degrades more gracefully when request rates spike — 3.68x latency increase versus 6-8.5x for point-prediction schedulers. Risk-aware scheduling pays off exactly when systems are stressed: the worst case is where the design matters.
