# Interleaved measurement — design proposal

Status: **proposal, not implemented**. This document describes a measurement
methodology upgrade for the benchmark loop and what hardware validation must
demonstrate before it ships. It exists so contributors with physical hardware
can validate the design rather than the project shipping it untested.

## The problem with the current sequence

The apply-measurement loop today is sequential: measure the baseline, apply the
change, measure the result. Two measured facts make this confounded:

- **A reboot alone shifts throughput.** Measured on DGX Spark GB10: identical
  configuration, throughput moved +3.4% across a reboot with no tuning change
  (evidence ledger entry 290). The machine drifts on its own.
- **Thermal state drifts within a session.** On thermally limited Macs the same
  benchmark measured 2–4x apart within a single session as thermal pressure
  accumulated (entry 344). The "before" and "after" measurements therefore run
  on physically different machines.

Sequential ordering adds a systematic bias: "before" always runs on a cooler,
less-degraded machine than "after". A change that is exactly neutral will, on a
thermally limited system, *appear* harmful when measured after a cold baseline.
A harmful change can hide inside noise in the other direction.

The noise-aware verdicts shipped in v0.4 (run spread as the noise floor;
regressions within noise no longer trigger auto-rollback) mitigate the symptom
but not the cause: they widen tolerance rather than remove the bias.

## The proposed design: interleaved A/B/A/B measurement

Instead of before-then-after, alternate the machine state across repetitions:

```
A (baseline) → apply → B → revert → A → apply → B → revert → A → apply → B
```

then compare the pooled A samples against the pooled B samples. Drift affects
both pools roughly equally because they are interleaved in time, so drift
cancels in the difference instead of biasing it.

### What this requires of the mutation machinery

1. **Reversible-in-session application.** Interleaving applies and reverts the
   change multiple times within one run. Today rollback is a terminal operation,
   not a toggle. Any target whose apply is not cleanly reversible in-session —
   reboot-required targets (`driver`, `cppc`, `amdmem` — already excluded from
   benchmarking), one-way state, or targets with settling time — cannot be
   interleaved and must keep sequential measurement.
2. **Settling awareness.** A/B transitions need thermal and clock settling
   between samples, or the B sample inherits the A state it is being compared
   against. How long is settling? That is itself a hardware measurement question
   — part of what validation must establish.
3. **Rollback interaction.** The final state must match the verdict: if the
   change is kept, the run ends applied; if reverted, the run ends reverted.
   The mutation count is user-visible (SSD write amplification is a non-issue
   here, but fan behaviour and power state are observable) and must be honest
   in the output.
4. **Sample size.** `A/B/A/B` per change doubles benchmark wall-clock time at
   the same repetition count, or halves effective samples at the same time
   budget. The statistical gain must justify that cost — again a validation
   question.

## What validation must demonstrate

Before this ships, hardware-owning contributors must measure, on real hardware
with a real inference workload:

1. **The magnitude of sequential bias.** Run a *no-op* change (apply and revert
   an already-applied setting) both sequentially and interleaved. If the
   sequential protocol reports a systematic delta for a null change while the
   interleaved protocol does not, the bias is real and the fix works. If both
   are flat, sequential bias is smaller than noise on that machine and the
   redesign may not earn its complexity.
2. **Settling time.** Measure how long after a clock-cap or power-cap change
   the throughput reaches its new steady state. Interleaving must wait at least
   this long per transition.
3. **The wall-clock cost.** Report total run time for the interleaved protocol
   at equal statistical power versus the sequential protocol.

The contribution pathway in `CONTRIBUTING.md` applies: exact hardware, exact
commands, raw data, scope statement. A null result (bias smaller than noise) is
as valuable as a positive one and will be documented honestly.

## Why not implement it now

Implementing mutation-cycling logic against only synthetic tests would violate
the project's own standard: the evidence ledger consistently shows host thermal
and power behaviour dominating measurement outcomes, and no development machine
available to the project exhibits that behaviour. The design is written down
here precisely so the first hardware validation run can test the methodology
itself rather than a guess at it.
