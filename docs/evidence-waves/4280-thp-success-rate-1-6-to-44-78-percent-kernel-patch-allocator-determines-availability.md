# Wave: entry 4280 (2026-12-26)

## 4280. thp allocation success rate jumps from 1-6 percent to 44-78 percent with kernel patch fixing atomic reservation: allocator behavior not fragmentation determines hugepage availability — measurement — https://ci.syzbot.org/patches/b3a11864-f2d3-4675-a682-d3d9bdbc7302

- Grade: A- (production measurement, Meta)
- Bucket: linux-memory. The thp availability fix quantified: hugepage success rate improves 10x with allocator fix making thp availability a kernel behavior issue not a fragmentation issue — allocator determines availability. Not fragmentation. Kernel behavior matters.
