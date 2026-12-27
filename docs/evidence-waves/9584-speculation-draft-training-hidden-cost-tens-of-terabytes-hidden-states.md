# Wave: entry 9584 (2026-12-26)

## 9584. Production draft-training analysis: training speculative-decoding drafts requires target hidden states for every token — a forward pass through the full frontier model — so a common data recipe writes tens of terabytes of hidden states before draft training begins, and changing the target checkpoint or captured layers requires regenerating the entire set; target weights plus draft training state can exceed per-GPU memory at long context. The deployment cost of speculation includes a hidden data-generation pipeline whose cost scales with target-model size and context length, not just the runtime acceptance arithmetic. https://arxiv.org/abs/2612.40677

- Grade: B+
- Bucket: speculation
