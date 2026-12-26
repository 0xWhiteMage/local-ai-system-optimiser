# Wave: entry 2773 (2026-12-26)

## 2773. fio mmap multi-thread benchmarks are corrupted by shared pages: first thread to touch a page loads it, others then read from memory — the 16gb/s artifact — measurement analysis — https://amann.dev/blog/2024/mmap_dive/

- Grade: B (measurement analysis)
- Bucket: measurement-methodology. Another benchmark artifact quantified: mmap io benchmarks with multiple threads silently become memory benchmarks after the first toucher — thread count scaling measurements are measuring page-cache sharing, not storage. Reported bandwidth can exceed the device's physical capability because most reads never hit the device. Replication of the instrumentation-first finding: validate what the benchmark measures before trusting what it reports.
