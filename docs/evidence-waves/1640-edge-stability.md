# Wave: entry 1640 (2026-12-24)

## 1640. edge inference on battery is stable and memory-bound: sustained rtx 4050 serving holds 131.7 tokens/s with 2.2 percent variance at 34w, confirming memory-bandwidth-bound operation — sustained-load measurement — https://arxiv.org/html/2603.23640
- Grade: B+ (systematic measurement)
- Bucket: measurement. A rare positive control: sustained consumer-GPU inference can be highly stable (CV 2.2%) when thermally unconstrained, with power flat at memory-bound levels. Cold-start model loading inflates the first run — reinforcing that benchmark methodology must exclude or separately report cold-start. The stability baseline makes thermal/contention interference effects measurable by contrast.
