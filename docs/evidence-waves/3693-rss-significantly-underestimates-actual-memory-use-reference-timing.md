# Wave: entry 3693 (2026-12-26)

## 3693. process rss differs significantly from memory actually in use because allocated pages are not immediately referenced and released pages are not immediately reclaimed: os-reported memory is a lagging indicator — measurement — https://par.nsf.gov/servlets/purl/10358304

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The rss accuracy gap documented: the standard memory metric measures residency at a point in time not working set need — capacity planning against rss misallocates in both directions. Memory accounting moved away from working-set because prediction is hard leaving operators with a misleading number. Monitoring memory correctly requires more than rss.
