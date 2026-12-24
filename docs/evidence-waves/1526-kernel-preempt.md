# Wave: entry 1526 (2026-12-24)

## 1526. even a single runnable application is repeatedly preempted by the kernel itself: timer interrupts inflict context-switch overhead on do-nothing loops — interrupt overhead analysis — https://doi.org/10.1145/1281700.1281704
- Grade: A (peer-reviewed measurement)
- Bucket: os-noise. The irreducible noise floor: a lone runnable process still loses CPU time to kernel interrupt servicing — preemption doesn't require competition. Context-switch cost analysis must include kernel-imposed interrupts even in 'dedicated' scenarios: the OS noise floor exists even when you own the whole machine.
