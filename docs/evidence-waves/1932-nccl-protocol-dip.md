# Wave: entry 1932 (2026-12-25)

## 1932. nccl picks the wrong protocol at 256kb-1mb message sizes on gb10 clusters: the ll128 dip is a software artifact not a hardware limit — dual rail only helps above 64mb — 110-cell target-hardware measurement — https://scinet.supercomputing.org/community/documents/173/05_-_Manas_GB10_network_behavior_-_NaamMainKya_RakhaHain.pdf
- Grade: A (target hardware, systematic 110-cell measurement)
- Bucket: distributed-inference. Decode-size collective messages hit a software protocol-selection artifact: bandwidth dips at exactly the message sizes decode uses because nccl chooses ll128 incorrectly — a fixable software issue masquerading as a hardware ceiling. Dual-rail hardware is wasted below 64mb messages. Collective performance at inference message sizes is implementation-determined, not fabric-determined — more evidence engine/library versions are performance variables.
