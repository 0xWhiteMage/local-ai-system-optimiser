# Wave: entry 2126 (2026-12-25)

## 2126. proactive reclaim reports success while saving nothing once cold pages exhaust: hot pages evict and fault back within the window — interval slowdowns reach 3.5x — experimental study — https://arxiv.org/abs/2612.02176
- Grade: A- (controlled experimental study)
- Bucket: memory-management. The full hotness-fragmentation study: reclaim has exactly two phases — productive cold-page reclamation then a futile hot-page churn phase where the interface still reports success. Memory.reclaim success is not evidence of memory savings. Hot-cold interleaving within pages (object placement) determines whether reclaim can work at all — an application-level property the kernel cannot fix.
