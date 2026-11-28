# CSE475 Fall2026 Group 08

**Course:** CSE475 – Machine Learning, East West University (Section: XX)
**Instructor:** Dr. Mohammad Rifat Ahmmad Rashid

| Student ID | Name | Main contribution |
|---|---|---|
| 2023-2-60-163 | Robayet Meherab | ... |
| 2023-3-60-001 | Shahed Hasan Nibir | ... |

## Assigned dataset
- **Dataset:** Bangla Movie Comments Dataset (9,000 comments, 3 classes)
- **Task:** Sentiment analysis (Negative / Positive / Neutral)
- **Language:** Bangla (Bangla script)

## Public Kaggle notebook
👉 `PASTE-YOUR-PUBLIC-KAGGLE-LINK-HERE`  (title: *CSE475 Fall2026 Group 08*)

## Results (test set, 15 % stratified hold-out, seed 42)
| Model | Accuracy | Macro F1 | Train time | Hardware |
|---|---|---|---|---|
| mBERT (`bert-base-multilingual-cased`) | __ | __ | __ min | Kaggle T4 |
| BanglaBERT (`csebuetnlp/banglabert`) | __ | __ | __ min | Kaggle T4 |

*(copy the numbers from `results/model_comparison.csv`)*

## Method summary
Cleaning → remove 185 texts with conflicting labels + exact duplicates (8,528 comments left) → stratified 70/15/15 split →
fine-tune both models (AdamW, lr 3e-5, batch 32, max length 128, early stopping on validation macro-F1) → evaluate once on the test set.

## Repository structure
```
CSE475_Fall2026_Group_08/
├── README.md
├── requirements.txt
├── notebooks/CSE475_Fall2026_Group_08.ipynb   (same notebook as Kaggle, with outputs)
├── report/CSE475_Fall2026_Group_08_Report.pdf
├── report/source/                              (LaTeX / Word source)
└── results/                                    (confusion matrices, curves, CSV tables)
```

## Dataset source
Add the original dataset link here (source/licence) – the CSV is not modified in this repo.
