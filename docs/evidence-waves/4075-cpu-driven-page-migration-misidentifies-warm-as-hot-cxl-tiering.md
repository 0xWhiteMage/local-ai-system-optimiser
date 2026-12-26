# Wave: entry 4075 (2026-12-26)

## 4075. cpu-driven page migration solutions often identify warm pages as hot while missing sparse hot pages: hardware-level access tracking identifies 47 percent hotter pages and yields 14 percent more performance — measurement — https://jiyuan.is/papers/asplos25-m5.pdf

- Grade: A+ (asplos peer-reviewed)
- Bucket: linux-memory. The tiering misidentification documented: software hot-page detection is structurally inaccurate because cpu-visible access patterns differ from true memory access patterns — memory tiering quality is measurement-limited. Hotness detection needs hardware. Software tiering is blind to real access.
