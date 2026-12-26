# Wave: entry 6228 (2026-12-26)

## 6228. production incident finds cgroup memory.current counting reclaimable page cache causing false memory pressure signals collapsing buffers into spill loops making demand accounting require reclaimable subtraction — production incident — https://github.com/spiceai/spiceai/issues/12531

- Grade: A- (production incident)
- Bucket: linux-evidence. Memory accounting trap production confirmed: raw memory.current structurally misleading for pressure detection making correct accounting mandatory — detection evidence hardened.
