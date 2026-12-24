# Wave: entry 1586 (2026-12-24)

## 1586. per-vma locks landed because mmap_lock was intractable: android launch improves 75 percent, pft benchmarks scale — lpc measurement summary — https://lpc.events/event/16/contributions/1271/attachments/936/1844/LPC2022_mmap_lock_scalability.pdf
- Grade: B+ (kernel-community measurements)
- Bucket: kernel-scaling. The mmap_lock wall is being dismantled piecewise in mainline: maple trees, per-VMA locks, speculative page faults each attack part of the serialization. Kernel version is again the performance variable — newer kernels parallelize fault handling that older ones serialize. Inference servers on LTS kernels years behind mainline are paying fault-handling costs upstream already removed.
