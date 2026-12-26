# Wave: entry 3969 (2026-12-26)

## 3969. tensor parallelism across nodes improves ttft from 90 to 30ms while tpot degrades from 0.86 to 11.56ms: prefill benefits from maximum parallelism while decode becomes communication-bound — measurement — https://arxiv.org/html/2507.14392

- Grade: A- (controlled measurement)
- Bucket: serving. The parallelism phase asymmetry quantified: the same scaling decision helps prefill and destroys decode simultaneously — tp degree selection is a phase-composition decision not a universal performance knob. Inter-node tp is decode-poison. Parallelism configuration is workload-phase-dependent.
