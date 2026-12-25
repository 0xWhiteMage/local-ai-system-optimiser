# Wave: entry 2241 (2026-12-25)

## 2241. embedding-based length prediction 2.66x lower error than bert-based: recycled internal embeddings predict remaining length — implementation measurement — https://proceedings.iclr.cc/paper_files/paper/2025/file/9eb8b5ccb0de594a16548f7c058fdadf-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: serving-config. The length-prediction state of the art: the model's own embeddings carry the information — external predictors are strictly worse. But even 2.66x better leaves real error, and per-prompt variance has a heavy-tailed floor (entry 2235). Prediction-assisted scheduling is real but bounded — consistent with the memoryless-population evidence.
