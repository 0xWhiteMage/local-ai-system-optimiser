# Wave: entry 5537 (2026-12-26)

## 5537. using both connectx-7 ports on gb10 drops link speed to 100gbps each because the 200gbps figure is single port making dual cable configurations halve per port bandwidth — vendor forum measurement — https://forums.developer.nvidia.com/t/dgx-spark-nccl-test-10gb-s-not-200-gbps-25-gb-s/350077/1

- Grade: B+ (vendor forum measurement)
- Bucket: gb10. The connectx port sharing: dual cabled gb10 links run at half speed making single port the full bandwidth configuration — measured. relevant to multi spark fabric design.
