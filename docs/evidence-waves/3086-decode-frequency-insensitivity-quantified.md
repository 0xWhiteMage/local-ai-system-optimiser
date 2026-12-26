# Wave: entry 3086 (2026-12-26)

## 3086. a 50 percent gpu frequency reduction increases decode latency less than 20 percent while a 10 percent reduction costs prefill 8-12 percent: frequency sensitivity is phase-shaped by memory-boundedness — measurement — https://www.mdpi.com/2079-9292/15/10/2139

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The frequency-transfer asymmetry quantified: decode wastes frequency it cannot use while prefill scales nearly linearly — the same clock setting is simultaneously wasteful for one phase and optimal for the other. Iteration-level frequency control exists because static clocks cannot serve both. Direct replication of the memory-bound mechanism through the frequency lens.
