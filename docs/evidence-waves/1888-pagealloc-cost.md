# Wave: entry 1888 (2026-12-25)

## 1888. page allocation is a third of buffered io cpu cost: scanning workloads spend 33-36 percent of cpu cycles allocating pages because reuse is low — buffered io scalability analysis — streamcache measurement — https://www.usenix.org/system/files/atc24-li-zhiyue.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: io-storage. The hidden cpu tax of buffered io on fast storage: page cache allocation itself dominates the kernel cost of streaming large files — model loading pays it. Direct-io style paths exist precisely because the page cache machinery is the bottleneck at nvme speeds. Connects to the directio 10.5x model-load finding: the mechanism is allocation overhead, not copy overhead.
