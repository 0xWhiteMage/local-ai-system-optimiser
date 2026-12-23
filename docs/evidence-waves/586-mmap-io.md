# Wave: entries through 586 (2026-12-24)

586. mmap on-device LLM IO behaviour (A- peer-reviewed ftrace): mmap execution is a repeated large sequential scan of weights — the bottleneck is DRAM available for page cache, not the IO interface; eviction causes repeated major faults
