# Wave: entry 9684 (2026-12-26)

## 9684. Measurement on Trainium 2 multi-engine NPU: legal schedules for a single fixed program transformation span 3.3x in latency, and the ranking of program transformations itself changes with the scheduling policy — tiling, loop order, hoisting, and mapping decisions cannot be evaluated independently of the schedule that executes them. Compiler optimization decisions are jointly coupled: comparing transformations under one schedule and comparing schedules under one transformation both produce orderings that do not transfer. Sequential or independent tuning of coupled decisions leaves most of the performance on the table. https://arxiv.org/abs/2612.32631

- Grade: A-
- Bucket: measurement-validity
