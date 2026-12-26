# Wave: entry 5405 (2026-12-26)

## 5405. each gb10 qsfp port is two separate 100g macs on distinct pcie x4 links so nccl needs both addressed for 200 gigabit making single interface configuration half speed — hardware documentation — https://github.com/graham33/nixos-dgx-spark/blob/main/playbooks/nccl-two-sparks/README.md

- Grade: B+ (hardware documentation + measurement)
- Bucket: gb10. connectx-evidence. The dual mac structure: 200g requires configuring both lanes making networking setup non obvious — documented measured.
