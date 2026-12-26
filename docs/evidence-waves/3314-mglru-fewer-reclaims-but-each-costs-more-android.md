# Wave: entry 3314 (2026-12-26)

## 3314. mglru decreases direct reclaim frequency 81 percent but increases total direct reclaim time 94 percent: fewer stalls each costing far more — measurement — https://lpc.events/event/16/contributions/1336/attachments/972/1895/Android%20MGLRU%20Evaluation.pdf

- Grade: B+ (production-adjacent evaluation)
- Bucket: linux-memory. The mglru tradeoff shape measured: the policy optimizes decision quality at the cost of per-decision expense — high-latency reclaim events increase 69 percent even as mid-latency ones decrease 41. Aggregate memory behavior improves while tail latency can worsen. The benefits-diminish-under-severe-constraint replication confirms mglru is not a universal win.
