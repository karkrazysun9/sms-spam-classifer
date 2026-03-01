# SMS Spam Detector (Deep Learning Midterm Project)

This repo trains an LSTM-based text classifier to detect SMS spam (spam vs ham).

## 1) Setup

### Create environment
```bash
python3 -m venv .venv
source .venv/bin/activate  # macOS/Linux
# .venv\Scripts\activate  # Windows PowerShell
pip install -r requirements.txt
```

## 2) Get the dataset (UCI SMS Spam Collection)

```bash
python -m src.download_data
```

This downloads `data/SMSSpamCollection` from the UCI repository and prepares `data/sms_spam.tsv`.

## 3) Train

```bash
python -m src.train --epochs 10
```

Outputs:
- `artifacts/model.pt`
- `artifacts/vocab.json`
- `artifacts/config.json`
- `artifacts/metrics.json`

## 4) Evaluate (test split)

```bash
python -m src.evaluate
```

Outputs:
- prints metrics to console
- `artifacts/confusion_matrix.csv`

## 5) Reproducibility
This project sets seeds and uses a fixed train/val/test split.

## 6) Report
Write your report using `report/REPORT_TEMPLATE.md`, then export to PDF as required by the assignment.
