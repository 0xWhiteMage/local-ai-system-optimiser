# Wave: entry 4136 (2026-12-26)

## 4136. application heap carries 18.8 percent external fragmentation in production at meta scale: allocator cached memory is a fifth of the heap invisible to application-level memory accounting — measurement — https://people.csail.mit.edu/delimitrou/papers/2024.asplos.memory.pdf

- Grade: A+ (asplos production measurement)
- Bucket: linux-memory. The allocator fragmentation tax quantified at scale: a fifth of heap memory is wasted in allocator caches making process memory reporting systematically misleading — memory usage is not memory use. Allocators hoard memory. Rss includes allocator overhead.
