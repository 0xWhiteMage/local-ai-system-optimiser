# Wave: entry 1928 (2026-12-25)

## 1928. ksm degrades co-running applications 1.6-5.8x even at hyperscaler scale: page comparison and checksum computation are a datacenter tax — dsa offload reduces it to 1.0-1.6x — atc measurement — https://www.usenix.org/system/files/atc25-ji.pdf
- Grade: A (peer-reviewed, production-motivated)
- Bucket: memory-management. The ksm harm evidence replicated at the strongest level yet: even hyperscalers deploying ksm deliberately for memory cost savings measure 1.6-5.8x degradation of co-running applications — the scanning tax is structural, not incidental. Offloading to hardware accelerators helps but doesn't eliminate it. For inference hosts: any ksm active on the machine is a direct tax on serving. Validates the existing doctor detection with production-scale evidence.
