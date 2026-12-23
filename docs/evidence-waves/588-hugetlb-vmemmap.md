# Wave: entries through 588 (2026-12-24)

588. HugeTLB vmemmap reclamation (B+ measured practitioner): HVO frees struct-page metadata — 1.75 GiB on 128 GiB systems, enough to turn OOM into working; THP does NOT help because it remaps without freeing metadata
