# Wave: entry 3961 (2026-12-26)

## 3961. mmap random read performance drops to nearly zero for five seconds when the page cache fills and eviction begins then recovers to only half of direct io: mmap has a hidden eviction cliff — measurement — https://cs.brown.edu/people/acrotty/pubs/p13-crotty.pdf

- Grade: A (cidr measurement)
- Bucket: linux-io. The mmap eviction cliff documented: page-cache pressure turns mmap io into a stop-the-world event invisible to the application — memory-mapped inference inherits kernel eviction behavior under memory pressure. Direct io is predictable where mmap is not. Memory pressure degrades mmap catastrophically.
