# Predicting Airline Passenger Satisfaction

Coursework for CMP6202 Artificial Intelligence and Machine Learning. Student ID: 26195276.

Six classification models are compared on a passenger survey. Random Forest gives the best result: 95.8% accuracy and an F1-score of 0.951 on unseen passengers.

## Contents

| File | Description |
|---|---|
| `airline_satisfaction.ipynb` | Full analysis: EDA, pre-processing, modelling and evaluation |
| `data/airline_passenger_satisfaction.zip` | Raw dataset as one CSV file in a ZIP (129,880 rows) |
| `data/data_dictionary.csv` | Description of each column |
| `data/processed/` | Pre-processed training and test sets (zipped CSV files), created by the notebook |
| `requirements.txt` | Python packages |

## How to run

**On your computer** (Python 3.10 or later):

```bash
pip install -r requirements.txt
jupyter notebook airline_satisfaction.ipynb
```

Then choose *Run all*. A full run takes about 3–5 minutes.

**In Google Colab:** open the link below and choose *Runtime → Run all*. The notebook reads the dataset from this repository, so no upload is needed.

https://colab.research.google.com/github/tgkcode4kid/airline-satisfaction/blob/main/airline_satisfaction.ipynb

All random steps use `random_state=42`, so the results can be repeated. Small differences are possible with other package versions.

## Dataset

Bhat, M.A. (n.d.) *Airline Passenger Satisfaction*. Licence: CC0 (Public Domain).
https://www.kaggle.com/datasets/mysarahmadbhat/airline-passenger-satisfaction

## Use of generative AI

Claude (Anthropic) helped to write and check the code and comments. The full declaration is in Section 1.3 of the report.
