# Wave: entry 1766 (2026-12-25)

## 1766. draft-model speculative decoding inverts against small models: draft forward-pass cost ratio 12.5 percent for 70b targets but 37.5 percent for 8b — acceptance rates can be higher yet the method still loses — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic measurement)
- Bucket: speculative-decoding. The economics are ratio-bound, not acceptance-bound: identical acceptance rates produce opposite outcomes depending on the draft/target cost ratio. Small models cannot afford draft models — speculative decoding is a large-model technique. Explains contradictory community reports: whether sd helps depends on which end of the model-size range you measure.
