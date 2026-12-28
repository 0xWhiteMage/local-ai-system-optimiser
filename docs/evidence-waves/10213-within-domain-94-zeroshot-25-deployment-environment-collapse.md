# Wave: entry 10213 (2026-12-26)

## 10213. Cross-environment deployment measurement for WiFi sensing on MMFi across 27 categories and four environments: within-domain accuracy is 0.9386 while zero-shot leave-one-environment-out collapses to 0.2471 — a 69-point deployment gap invisible in standard evaluation. Three-modality attribution localizes the failure: action semantics are environment-invariant (skeleton 0.9973, mmWave 0.5185) but the CSI observation layer is not. Geometry-first pretraining with frozen encoder and linear readout recovers +8.07pp at ten labeled samples — but the gain is FAMILY-scoped, not capacity-scoped: a stronger ResNet2D student REVERSES it by 2.26pp and a Transformer backbone also reverses it. More capacity can harm cross-environment transfer: the pretraining benefit depends on inductive-bias match, not scale. Within-domain benchmark numbers are meaningless for deployment when environment shift collapses accuracy 4x — environment-held-out evaluation is the minimum honest protocol for any sensor system. Modality choice determines environment sensitivity more than model choice. https://arxiv.org/abs/2612.41064

- Grade: A
- Bucket: measurement-validity
