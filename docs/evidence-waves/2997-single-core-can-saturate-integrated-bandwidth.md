# Wave: entry 2997 (2026-12-26)

## 2997. a single cpu core can almost fully utilize available memory bandwidth on integrated platforms: memory parallelism requirements are modest, so few active cores suffice to interfere — measurement — https://hipert.unimore.it/people/marko/papers/ETFA17.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: gb10. Why interference is so cheap to cause: one busy core suffices to consume most of the fabric — even light background activity degrades gpu decode on unified memory. The corollary for capacity planning: unified-memory inference hosts must be nearly idle outside inference to hit rated decode speeds. System quietness is worth more than most tuning.
