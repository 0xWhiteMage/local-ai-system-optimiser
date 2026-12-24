# Wave: entry 1502 (2026-12-24)

## 1502. dirty-ratio throttling is priority-blind: foreground tasks block on dirty pages written by background tasks because throttling is system-wide — io path analysis — https://usenix.org/system/files/conference/fast17/fast17-kim-sangwook.pdf
- Grade: A (peer-reviewed holistic analysis)
- Bucket: io-path. The dirty-throttle fairness hole: a single system-wide dirty ratio blocks any writer when total dirty memory crosses the threshold — regardless of who dirtied it. Background batch writes can stall foreground interactive writes. I/O priority doesn't apply to dirty throttling: priority mechanisms have coverage gaps at every layer of the IO stack.
