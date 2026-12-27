# Wave: entry 6366 (2026-12-26)

## 6366. fleet observation finds usb pd firmware banks inconsistent after ota updates with versions depending on update path while esrt reports success making firmware state verification unreliable from update status alone and relevant since pd state causes stuck low power — operational fleet observation — https://forums.developer.nvidia.com/t/dgx-spark-usb-pd-firmware-discrepancy-despite-successful-ota-update/391151

- Grade: B+ (fleet observation)
- Bucket: linux-evidence. Update hazard evidence compounding: firmware update success reports do not imply consistent firmware state so post update verification must read actual component versions not update status — update evidence.
