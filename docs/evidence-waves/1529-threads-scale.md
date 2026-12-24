# Wave: entry 1529 (2026-12-24)

## 1529. thread scaling limits are implementation artifacts not intrinsic: user-level threading with o(n) operations removed scales to 100,000 threads matching event-driven — threading analysis — https://www.usenix.org/legacy/publications/library/proceedings/hotos03/tech/full_papers/vonbehren/vonbehren.pdf
- Grade: A (peer-reviewed, classic systems analysis)
- Bucket: threading. The threads-don't-scale myth: scaling limits came from O(n) scheduler operations and kernel crossings — remove them and threads match event-driven performance to 100k threads. Architecture debates (threads vs events) were implementation-quality debates in disguise. Prescient for inference serving: concurrency-model choices matter less than their implementation overheads.
