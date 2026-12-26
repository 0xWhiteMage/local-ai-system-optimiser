# Wave: entry 4155 (2026-12-26)

## 4155. mglru uses a pid controller feedback loop to balance refault percentages between anon and file pages proportional to swappiness: modern reclaim is control theory not heuristics — measurement — https://docs.kernel.org/mm/multigen_lru.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The mglru control system documented: reclaim decisions use feedback-driven proportional control making static tuning knobs indirect inputs to a control system not direct commands — memory management is closed-loop. Swappiness is a reference input. Reclaim is a pid controller.
