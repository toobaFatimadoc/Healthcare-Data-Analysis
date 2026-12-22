# Predicting Diabetes from Health Measurements (Excel)

> **⚠️ This is a learning project, not a medical tool.**
> It was built to practise data analysis. It must not be used to diagnose, screen or treat anyone.
> Please talk to a doctor about real health questions.

Can a simple model predict whether a patient has diabetes from routine measurements such as glucose,
BMI, blood pressure and age? The whole analysis is in one Excel workbook,
**`Diabetes_Prediction_Excel.xlsx`**, built with live formulas: change an input and every result updates.

## Results (test set: 154 patients the models never saw)

| Model | Accuracy | Recall | Precision | Diabetes cases caught | Missed cases | False alarms |
|---|---|---|---|---|---|---|
| Baseline (always predicts "no diabetes") | 64.9% | 0.0% | 0.0% | 0 of 54 | 54 | 0 |
| Logistic regression | 70.8% | 50.0% | 60.0% | 27 of 54 | 27 | 18 |
| **Decision tree (max depth 4)** | **79.2%** | **72.2%** | **69.6%** | **39 of 54** | **15** | 17 |

**In plain words**
- The baseline is right 65% of the time just by always saying "no diabetes", yet it finds **none** of the
  54 people who have diabetes. Accuracy alone is misleading, so recall (cases caught) matters most here.
- Both models beat the baseline. The decision tree did best: right about 4 in 5 times, and it catches
  about 7 in 10 diabetes cases.
- **Glucose is the most important measurement** for both models, followed by BMI.
- Even the best model missed 15 people with diabetes, so it is not good enough for real use.

## What is in the workbook

| Sheet | What it does |
|---|---|
| About | Project summary, the "not a medical tool" note, sheet guide and colour key |
| 1 Data | The original 768 rows, impossible zeros highlighted in red, and a `Set` column (614 Train / 154 Test) |
| 2 Explore | Outcome balance and average measurements with and without diabetes (`COUNTIF`, `AVERAGEIFS`, charts) |
| 3 Cleaning | Counts the impossible zeros (`COUNTIF`) and works out each training-set median (`MEDIAN`) |
| 4 Clean Data | Each impossible 0 replaced with the training median (`IF`) |
| 5 Models | Baseline, logistic regression weights with training averages and spreads, and the decision-tree rules |
| 6 Predictions | Every model's prediction for every patient, as Excel formulas (`SUMPRODUCT`, `EXP`, nested `IF`) |
| 7 Results | Test-set accuracy, recall, precision and confusion matrices (`COUNTIFS`), baseline and models side by side, chart, plain-words explanation |

## Data

[Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
(originally from the National Institute of Diabetes and Digestive and Kidney Diseases). 768 women of
Pima heritage aged 21+, 8 measurements each, and `Outcome` (1 = diabetes). A CSV copy is in
`data/diabetes.csv`.

### Impossible values and how they were handled

A value of **0** is impossible for these measurements in a living person. It really means "not measured".

| Column | Rows recorded as 0 | Replaced with (training median) |
|---|---|---|
| Insulin | 374 (48.7%) | 125 |
| SkinThickness | 227 (29.6%) | 29 |
| BloodPressure | 35 (4.6%) | 72 |
| BMI | 11 (1.4%) | 32.4 |
| Glucose | 5 (0.7%) | 117 |

The medians are calculated from **training rows only** (zeros left out), so nothing from the test set
leaks into training. No rows were deleted.

## Method

1. **Explore** the data and flag impossible values.
2. **Split** the rows 80/20 into training (614) and test (154), keeping about 35% diabetes cases in both.
3. **Clean** the impossible zeros using training medians.
4. **Build** three models from the training rows:
   - **Baseline:** always predicts the most common answer in training ("no diabetes").
   - **Logistic regression:** standardises each measurement, multiplies it by a learned weight, adds them
     up and converts the total into a probability. Diabetes is predicted when the probability is 0.5 or
     more. The cut-off is a yellow cell in `5 Models`, so you can try other values.
   - **Decision tree:** up to 4 yes/no questions, for example "Is glucose above 154.5?".
5. **Evaluate** all three on the test rows only, side by side.

**What was done outside Excel:** Excel cannot fit a logistic regression or a decision tree without
add-ins. So Python (scikit-learn) did two things, both from the training rows only. It picked the random
80/20 split (stratified, `random_state=42`), and it learned the regression weights and the tree's rules.
Those learned numbers are typed into the `5 Models` sheet in blue. Everything else (cleaning, medians,
predictions, metrics and confusion matrices) is calculated by Excel formulas. The Excel predictions
match the Python predictions for all 768 patients.

## How the model could be wrong or unfair

- **One narrow group of people.** Everyone in the data is a woman of Pima heritage aged 21+, from data
  collected decades ago. The model has never seen men, children or other populations, and could be badly
  wrong for them without any warning.
- **Missed cases.** The best model still told 15 people with diabetes that they did not have it.
- **Filled-in data.** Almost half of the insulin values were missing and replaced with a typical value.
- **Small test set.** With 154 test patients, a different random split could move the scores by several
  points.

## Files

```
├── Diabetes_Prediction_Excel.xlsx   # the full project in Excel
├── data/diabetes.csv                # the dataset
└── README.md
```

---
*Learning project, not a medical tool.*
