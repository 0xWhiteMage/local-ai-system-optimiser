# Wave: entry 9903 (2026-12-26)

## 9903. Compile-time-specialisation interpreter study measured with hardware counters and bootstrap confidence intervals across eleven benchmarks: specialisations cut retired instructions 2.49x and speedups generally track instruction counts — with one instructive exception: a conditional move chosen by the C compiler, INVISIBLE in the instruction count, cost a tight loop more than half its speed. Instruction-count models are blind to microarchitectural effects: the same instruction count can differ twofold in wall time because data-dependent branch versus branchless choices do not appear in the count. Compiler transformations can silently invert optimisation outcomes at the hot-loop level — the compiler inserted the slow path while satisfying every static metric. Measurement at the counter level, not the IR level, is required to even detect the inversion; profiling interpreted-language optimisations by instruction counts alone will certify regressions as improvements. https://arxiv.org/abs/2612.35530

- Grade: A-
- Bucket: measurement-validity
