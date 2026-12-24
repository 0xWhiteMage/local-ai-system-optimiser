# Wave: entry 1613 (2026-12-24)

## 1613. proactive reclaim turns predatory when cold pages run out: memory.reclaim reports success while evicting hot pages, with interval slowdowns up to 2.7x — experimental study — https://arxiv.org/abs/2612.02176
- Grade: A- (systematic experimental study)
- Bucket: memory-management. Proactive reclaim has a hidden phase transition: while cold pages exist, reclaim is nearly free; once exhausted, the kernel keeps satisfying requests by evicting HOT pages — every one faulting back within the settle window — with interval slowdowns reaching 2.7-3.5x while the interface still reports success. memory.reclaim success does not mean memory was saved. Proactive reclaim tuning is therefore workload-hotness-dependent — another operating-point function, corroborating the read-only treatment of reclaim knobs.
