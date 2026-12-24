# Wave: entry 1201 (2026-12-24)

## 1201. kyber io scheduler matches none at peak throughput but reduces cpu efficiency — iiswc energy characterization — https://atlarge-research.com/pdfs/2026-iiswc-nvme-energy.pdf
- Grade: A (peer-reviewed, energy-instrumented storage-stack characterization)
- Bucket: io-scheduler. Kyber saturates modern NVMe identically to no scheduler at peak — but measurably increases CPU load, reducing efficiency. On fast NVMe the scheduler is at best neutral for throughput and negative for CPU cost: 'none' is the measured-correct default for inference model loading.
