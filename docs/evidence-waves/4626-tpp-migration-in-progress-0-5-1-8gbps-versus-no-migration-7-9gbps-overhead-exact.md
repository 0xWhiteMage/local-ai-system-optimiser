# Wave: entry 4626 (2026-12-26)

## 4626. tpp page migration in progress achieves only 0.5-1.8 gb/s bandwidth versus 7-9 gb/s with no migration making migration overhead outweigh placement benefit until migration completes — measurement — https://www.usenix.org/system/files/osdi24-xiang.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: linux-memory. The migration cost quantified: active tiering reduces bandwidth 5-10x during migration making transparent tiering harmful unless working sets are stable — migration costs 5-10x. Stability required. Tiering conditional.
