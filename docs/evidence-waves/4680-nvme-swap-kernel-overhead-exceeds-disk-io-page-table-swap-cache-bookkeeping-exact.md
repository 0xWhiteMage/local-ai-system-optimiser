# Wave: entry 4680 (2026-12-26)

## 4680. on nvme-backed swap the kernel overhead from page table walks swap cache lookups and block-layer bookkeeping frequently exceeds the disk io time making the kernel not storage the page fault bottleneck — measurement — https://www.computer.org/csdl/proceedings-article/ispass/2026/510300a125/2gNOViJGe9q

- Grade: A- (peer-reviewed measurement, ISPASS)
- Bucket: linux-memory. The swap bottleneck inversion: with modern flash the kernel software path costs more than the device making swap performance a kernel-engineering problem not a hardware one — kernel exceeds device. storage not bottleneck. software-bound.
