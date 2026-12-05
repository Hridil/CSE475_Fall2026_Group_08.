# CSE475 Fall 2026 — Final Project: Transformer-Based Text Classification

**Course:** CSE475 — Machine Learning  
**Institution:** Department of Computer Science and Engineering, East West University, Dhaka, Bangladesh  
**Course Section:** Section 03  
**Group Number:** `Group_08`  
**Assigned Dataset:** `Bangla Movie Comments - Dataset.csv`

## 1. Group Details

| Student ID | Name | Main Contribution |
| :--- | :--- | :--- |
| 2023-2-60-163 | Robayet Meherab | Data preprocessing, EDA, Model 1 (mBERT), Error analysis, GitHub & Kaggle packaging |
| 2023-3-60-001 | Shahed Hasan Nibir | Model 2 (BanglaBERT), evaluation & comparison, report writing |

## 2. Dataset, Task & Language

* **Assigned Dataset:** `Bangla Movie Comments - Dataset.csv`
* **Task:** 3-Class Sentiment Analysis (`0`: Negative, `1`: Positive, `2`: Neutral)
* **Language:** Bangla (Bangla script)
* **Preprocessing Summary:** Dropped 8 empty spreadsheet summary columns and 1 missing-label row, applied Unicode NFC normalization and whitespace cleanup, and removed 186 conflicting-label texts (372 rows) and 102 exact duplicates to prevent data leakage.
* **Final Clean Size & Split:** `8,526` unique comments (`Negative: 2,871`, `Positive: 2,880`, `Neutral: 2,775`), split using a fixed stratified `70 / 15 / 15` split (`SEED = 42`):
  * **Train:** 5,968
  * **Validation:** 1,279
  * **Test:** 1,279

## 3. Project Links

* **Public Kaggle Notebook (`CSE475_Fall2026_Group_08`):** <https://www.kaggle.com/code/abidmahmudhimel/cse475-fall2026-group-08>
* **Public GitHub Repository:** <https://github.com/Hridil/CSE475_Fall2026_Group_08.>

## 4. Test-Set Results Summary

Both models were fine-tuned on the exact same stratified split (`max_length = 128`, `batch_size = 16`, `learning_rate = 2e-5`, `epochs = 5` with early stopping, `weight_decay = 0.01`, `SEED = 42`) and evaluated on the held-out test set (`1,279` samples).

| Model | Hugging Face ID | Test Accuracy | Macro Precision | Macro Recall | Macro F1 | Weighted F1 | Training Time | Hardware |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Model 1: mBERT** | `bert-base-multilingual-cased` | **84.68%** | 84.69% | 84.68% | **84.67%** | 84.68% | 389.7s (6.50 min) | Kaggle Tesla T4 GPU |
| **Model 2: BanglaBERT** | `csebuetnlp/banglabert` | **87.18%** | 87.18% | 87.17% | **87.14%** | 87.17% | 244.3s (4.07 min) | Kaggle Tesla T4 GPU |

* **Minimum Performance Requirement (`> 70%` Test Accuracy & Macro F1):** **PASSED** by both models.
* **Key Finding:** BanglaBERT outperformed mBERT by **+2.50%** in Test Accuracy and **+2.47%** in Macro F1 while training **37.3% faster**, reducing Positive–Negative cross-polarity errors by **41.9%**.

## 5. Repository Structure

```text
CSE475_Fall2026_Group_08/
├── README.md
├── requirements.txt
├── notebooks/
│   └── CSE475_Fall2026_Group_08.ipynb
├── report/
│   ├── CSE475_Fall2026_Group_08_Report.pdf
│   └── source/
│       └── CSE475_Fall2026_Group_08_Report.docx
└── results/
    ├── eda_plots.png
    ├── loss_curve_mBERT.png
    ├── loss_curve_BanglaBERT.png
    ├── confusion_matrix_mBERT.png
    ├── confusion_matrix_BanglaBERT.png
    ├── model_comparison_chart.png
    ├── model_comparison.csv
    ├── classification_report_mBERT.csv
    ├── classification_report_BanglaBERT.csv
    └── test_predictions_and_errors.csv
```

## 6. Reproducibility

1. Open the public Kaggle notebook: `CSE475_Fall2026_Group_08`.
2. Ensure **GPU T4** accelerator and **Internet** access are enabled.
3. Attach `Bangla Movie Comments - Dataset.csv` and run all cells sequentially (`SEED = 42` is fixed across Python, NumPy, and PyTorch).