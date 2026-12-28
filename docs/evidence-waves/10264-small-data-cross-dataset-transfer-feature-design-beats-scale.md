# Wave: entry 10264 (2026-12-26)

## 10264. Cross-dataset EEG component-classification evidence: the default tool ICLabel trains on diverse datasets with expert and crowdsourced labels but relies on spatial scalp-map features. A bag-of-waves temporal-morphology classifier trained on a SINGLE dataset of 27 subjects — with expert labels for only 16 percent of its components — matches ICLabel on cross-dataset evaluation using no spatial features, via unsupervised per-subject feature reweighting matched to target statistics. Feature design beats data scale when the features are shift-invariant in the right way: waveform morphology is what artifacts and brain signals differ in, so clustering it transferably compresses the learning problem. The cross-dataset correction is per-subject and unsupervised — no target labels needed, because covariate shift in the feature statistics is itself measurable. Reinforces the EEG-artifact evidence (10104): representation choice determines what transfers across recording conditions, and small-data-plus-good-features competes with big-data-plus-weak-features. https://arxiv.org/abs/2612.40213

- Grade: A
- Bucket: measurement-validity
