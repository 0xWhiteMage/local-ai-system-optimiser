# Wave: entry 1276 (2026-12-24)

## 1276. four os-level protections against host-cpu interference compared on production serving: rt scheduling on the enginecore thread versus numa isolation versus cgroup weights — measurement-driven colocation study — https://arxiv.org/abs/2609.05425
- Grade: A (controlled 10-run means with bootstrap CIs, multiple frameworks and models held out)
- Bucket: protect-target. Direct comparison of OS-level protections for inference serving: nice values, cgroup CPU weighting, targeted SCHED_FIFO on the runtime-identified EngineCore thread, and NUMA isolation — measured across interference types with P95/P99 micro-stage attribution. Protection effectiveness is interference-type dependent; targeted RT on the critical thread is surgical where blanket approaches are not — corroborating the project's measurement-guided protect design over blanket priority.
