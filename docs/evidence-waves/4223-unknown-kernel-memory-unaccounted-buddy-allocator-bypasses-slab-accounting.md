# Wave: entry 4223 (2026-12-26)

## 4223. kernel memory allocated via get free pages bypasses slab accounting making it invisible in meminfo: unaccounted kernel memory is a systematic blind spot in linux memory reporting — measurement — https://blogs.oracle.com/linux/oled-memstate

- Grade: B+ (vendor diagnostic documentation)
- Bucket: linux-memory. The kernel memory blind spot documented: direct buddy allocator usage is invisible in standard memory reporting making kernel memory consumption systematically underreported — kernel memory is hidden. Accounting is incomplete. Unknown memory exists.
