# Wave: entry 9998 (2026-12-26)

## 9998. Production deployment measurement from Tencent Yuanbao Search on a 1.32B-parameter ranker serving general plus specialist vertical queries: targeted weight editing changed only 0.158 percent of stored weight values, raised positive-to-negative ratio 4.90 percent on target vertical queries while costing only 0.36 percent on general queries, at 87.5 percent lower GPU-hours than one historical full fine-tuning run — validated in a separate two-week online A/B test. The adaptation-versus-generality trade-off is measurable and controllable per-margin: specifying which score gaps to change and which to preserve converts an uncontrolled fine-tuning side effect into a bounded surgical edit. Full fine-tuning is 8x more expensive than necessary for vertical adaptation when the interference structure is understood. Production systems can measure and bound cross-domain interference rather than accepting it as the cost of adaptation — the deployment cost of retraining is mostly unnecessary computation applied to weights that did not need to move. https://arxiv.org/abs/2612.40698

- Grade: A-
- Bucket: measurement-validity
