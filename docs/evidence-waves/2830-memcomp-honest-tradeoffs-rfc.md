# Wave: entry 2830 (2026-12-26)

## 2830. in-memory compression of reclaimed pages rfc: beats zram and zswap on refault p99 by 37 percent without real swap but 4.8x slower with real swap — full tradeoff table published — kernel rfc — https://lore-kernel.gnuweeb.org/linux-mm/avrliOfBi326au6B@kernel.org/t/

- Grade: A- (kernel rfc measurement)
- Bucket: linux-memory. A model of honest kernel measurement: the new compression approach wins without real swap and loses with it — both numbers published. Even compression-layer performance inverts with the backing configuration: whether swap exists changes which in-memory mechanism is correct. The experimental-method standard: paired boots, honest negatives, and explicit uncertainty about phone deployment.
