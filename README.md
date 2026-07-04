# Assignment 2 — Sanskrit-to-English NMT

**Vihan Sharma  •  G25AIT1226  •  Prof. Deeksha Varshney**

---

## Contents of this zip

| File | Purpose |
|---|---|
| `G25AIT1226_Vihan_Sharma.ipynb` | Full training + inference notebook (run this) |
| `Report_Vihan_Sharma_G25AIT1226.pdf` | Written report (7 pages) |
| `submission.csv` | Model predictions on the test set (Sanskrit source → English translation) |
| `README.md` | This file |

## How to run

1. Download the dataset from https://drive.google.com/drive/folders/18WzXc0jMGuTe_gqy3SGf1VpOiRGZ2-xs
2. Place the 6 CSV files inside a `data/` folder next to the notebook. The loader accepts either the canonical filenames (`train_sa.csv`, `train_en.csv`, ...) or the size-suffixed ones (`train_sa_10000.csv`, `dev_sa_1000.csv`, ...).
3. Open the notebook and Run All. Every dependency (`torch`, `sentencepiece`, `nltk`, `bert-score`, `pandas`, `matplotlib`, `tqdm`) is installed by the first cell.
4. The final `submission.csv` is written to the same directory once the last inference cell finishes.

## Runtime expectation

- Training: ~25 min on an NVIDIA T4, ~40 min on Apple Silicon MPS.
- Inference (beam 5, test set): ~1–3 min depending on hardware.

## What was and wasn't used

- **Built from scratch:** Transformer (multi-head attention, positional encoding, encoder/decoder blocks), beam-search decoder, label-smoothed loss, Noam LR schedule.
- **Standard libraries:** PyTorch, SentencePiece, NLTK (for BLEU), `bert-score` (for BERTScore).
- **Only pre-trained model touched:** RoBERTa-large (loaded internally by `bert-score` for evaluation only — not used in the translation model itself).
- **No external APIs. No pre-trained MT weights. Only the provided dataset for training.**

## Note on the Bhagavad Gita section

Section 11 of the notebook feeds four Gita verses **at inference time only** as an out-of-domain probe. This is not training-data augmentation — the verses never touch the tokenizer or the training loop. It's a qualitative diagnostic that demonstrates the model has learned a distribution-specific mapping (software tutorials + Bible + narrative) rather than general Sanskrit, which strengthens the "Limitations" section of the report.
