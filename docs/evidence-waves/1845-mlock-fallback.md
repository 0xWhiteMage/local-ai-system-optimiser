# Wave: entry 1845 (2026-12-25)

## 1845. silent mlock fallback causes slow cold-process decode: first four requests run at 109-114 t/s then climb to 148 — the rlimit_memlock default silently skips the pinning, so warmup measures fault-in not steady state — xe-serve measurement — https://github.com/SergiioB/xe-serve/issues/6
- Grade: B+ (documented reproduction with mechanism)
- Bucket: memory-management. The warmup mystery explained at mechanism level on a second engine: mlock silently fails under default rlimits, so the model faults in across the first requests — decode measurements in the first minutes of a fresh process measure page faults, not the engine. Cross-confirms the 5090 90-second mystery utilization and the cold-start phase breakdowns: warmup discipline is not optional methodology, and silent fallback means operators cannot tell whether pinning even happened.
