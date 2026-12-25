# Wave: entry 2595 (2026-12-25)

## 2595. io schedulers add 6-20 percent latency on fast nvme: mq deadline and kyber cost 6-7 percent, bfq up to 20 percent — none often correct — hotstorage measurement — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: storage-io. The io scheduler value inversion on modern hardware: scheduling logic designed for slow disks costs measurable latency on fast nvme where device latency is already low. The correct io scheduler for fast storage is frequently none — replication of the hardware-era-dependent tuning evidence. Model loading and checkpoint io on nvme inherit this — distribution defaults may misallocate scheduler logic.
