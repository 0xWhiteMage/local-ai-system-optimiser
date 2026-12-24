# Wave: entry 1304 (2026-12-24)

## 1304. swappiness is a cost ratio not an aggressiveness dial: anon_prio equals swappiness and file_prio equals 200 minus it — kernel mechanism documented — https://chrisdown.name/2018/01/02/in-defence-of-swap.html
- Grade: B+ (kernel-mm practitioner documentation, mechanism verified in mm/vmscan.c)
- Bucket: swap. What vm.swappiness actually does: biases reclaim between anonymous and file pages by relative cost — anon_prio = swappiness, file_prio = 200 - swappiness — it is not a 'how much to swap' dial. The correct value depends on hardware swap-in cost relative to file refault cost: on fast SSDs parity (100) can be right, on spinning disks low values. Most tuning advice misunderstands the mechanism entirely — validating the project's read-only advisory stance on swappiness.
