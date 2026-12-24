# Wave: entry 1415 (2026-12-24)

## 1415. preempt_rt halves worst-case latency but threaded interrupts impose a single-priority compromise — measured evaluation — https://www.mdpi.com/2079-9292/10/11/1331
- Grade: A (peer-reviewed systematic measurement)
- Bucket: real-time. PREEMPT_RT quantified: worst-case response latency drops from ~329us to ~118us average on ARM devices — real but modest, and 90% of latencies were already below the max. The tradeoff: all interrupt handlers become schedulable threads that must share fixed priorities, and a device shared by threads of differing priorities has no good priority assignment. RT kernels trade mean performance and priority flexibility for worst-case bounds.
