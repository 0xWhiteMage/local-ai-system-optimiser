# Wave: entry 2135 (2026-12-25)

## 2135. dgx spark ownership handoff costs: cold first touch reaches 35x steady reuse — explicit allocation spends 264ms per 256mb in setup-teardown versus 0.22ms managed — target-hardware characterization — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost172s2-file3.pdf
- Grade: A- (target-hardware characterization, sc26)
- Bucket: gb10-platform. Unified memory does not mean ownership-free: the cpu-gpu handoff penalty is real and policy-dependent. Cold first-touch is 35x steady-state — warmup matters enormously on this platform. Managed memory's lifecycle cost advantage (1000x cheaper setup) explains why engines using it load faster despite paying per-access handoff. Memory-strategy choice on gb10 is a measured tradeoff, not a default.
