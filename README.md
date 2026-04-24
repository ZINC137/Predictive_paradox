# Predictive Paradox — IITG.ai Recruitment

A recruitment task by IITG.ai to forecast next-hour electricity demand on the national grid using only classical ML — no deep learning or autoregressive models allowed.

We built an end-to-end pipeline using Random Forest, with rolling-median anomaly detection, lag/rolling features to give the model a sense of time, and a strict 2023 chronological hold-out for evaluation.

## Result
| Metric | Value |
|--------|-------|
| **Test MAPE** | **4.340%** |
| Test MAE | 495.84 MW |
| Test RMSE | 676.65 MW |

---

## Files
- `Coding_part.ipynb` — Full pipeline notebook
- `report.pdf` — Methodology & analysis report

---

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/Predictive-Paradox.git
cd Predictive-Paradox
pip install -r requirements.txt
```

Place the three dataset files in the root directory, then run `Coding_part.ipynb`.

---

## Dataset Files Needed
- `PGCB_date_power_demand.xlsx`
- `weather_data.xlsx`
- `economic_full_1.csv`

> Full methodology, feature engineering rationale, and feature importance analysis are in `report.pdf`.
