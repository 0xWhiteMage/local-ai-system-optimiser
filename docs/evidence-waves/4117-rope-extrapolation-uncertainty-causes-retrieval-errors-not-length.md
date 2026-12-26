# Wave: entry 4117 (2026-12-26)

## 4117. long context retrieval errors stem from attention uncertainty under rope extrapolation not from length itself: maintaining pretrained attention patterns improves extrapolation — measurement — https://aclanthology.org/2025.coling-main.600.pdf

- Grade: A (peer-reviewed analysis)
- Bucket: serving. The attention uncertainty mechanism documented: rope extension beyond trained length introduces attention distribution noise causing retrieval errors independent of the models theoretical capacity — long context failure is a calibration failure not a capacity failure. Context extension corrupts attention. Extrapolation noise causes errors.
