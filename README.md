# 3162-Project-NJH
Data Mining Project Repo

Contribution Log
Noah J Harden, Solo Contributor, 100%


Workflow Documentation

    KNIME Workflow Overview: The final pipeline loads the cleaned heart disease dataset, one-hot encodes the categorical features, splits it 80/20 with stratification, normalizes the data using parameters fitted on the training set, and trains a Naive Bayes model on a training set in which the female patients' sick cases have been oversampled with SMOTE. Predictions are split by sex, and female patients are classified with a lower decision threshold (0.01) while male patients keep the default 0.5, then each group is scored for accuracy, precision, recall, F1 and ROC-AUC.


Group Agreement & Attestation

By signing below, all team members confirm that the work contained within this repository is the result of a collaborative effort and that all individual contributions are fairly represented in the log above.

        Member 1 (Name): Noah J Harden Date: 12/5/2026


# Heart Disease Prediction: Week 5 Corrected Pipeline (KNIME)

Clinical Diagnostic Intelligence & Fairness project. This workflow predicts heart disease with a Naive Bayes
model and corrects the gap in recall between male and female patients.

## Contents

| File | Description |
|---|---|
| `Week5_Corrected_Pipeline.knwf` | KNIME workflow (baseline, SMOTE and threshold corrections) |
| `data/cleaned_heart.csv` | Cleaned dataset from Week 3 (918 rows, 13 columns, includes the `Chol_Missing` flag) |
| `Week5_Report` | Before-and-after table and explanation of each correction |
| `screenshots/` | Pipeline canvas and result screenshots |

## Requirements

- KNIME Analytics Platform [version: fill in]
- Extension that provides the **SMOTE** node [name: fill in, e.g. the KNIME extension you installed]
- No other external data or software is needed.

## How to run

1. Open KNIME and import the workflow: File > Import KNIME Workflow, then select `Week5_Corrected_Pipeline.knwf`.
2. Open the **CSV Reader** node and point it to `data/cleaned_heart.csv` (or keep the relative path if the
   data folder sits next to the workflow).
3. Select the whole workflow and choose **Execute all**. No manual steps are required.
4. Open the Scorer and ROC Curve nodes to read the results (see below).

All random steps use fixed seeds (Table Partitioner and SMOTE), so a rerun reproduces the same results.

## Pipeline overview

1. **CSV Reader**: loads the cleaned dataset.
2. **Number to String**: converts the target `HeartDisease` to a nominal column for classification.
3. **One to Many**: one-hot encodes ChestPainType, RestingECG and ST_Slope.
4. **Table Partitioner**: 80% training and 20% test, stratified on HeartDisease, fixed seed.
5. **Normalizer** (fitted on all training rows) and **Normalizer (Apply)** (test set, same parameters).
6. **Baseline branch**: Naive Bayes Learner and Predictor trained on the normalized training data.
7. **Correction 1, SMOTE branch**: Row Filter (Sex = F) on the normalized training data, SMOTE on the female rows,
   Concatenate with the male training rows, then Naive Bayes Learner and Predictor.
8. **Correction 2, threshold adjustment**: Row Splitter by Sex on the predictions, then a Rule Engine on the
   female rows (`$P (HeartDisease=1)$ >= t => "1"`, `TRUE => "0"`) followed by a Scorer. Male patients keep the default 0.5.
9. **Evaluation**: Scorer and ROC Curve nodes for each sex (accuracy, precision, recall, F1, ROC-AUC).

The test set is never resampled; SMOTE is applied to training data only.

## Final pipeline

SMOTE-trained Naive Bayes model with a female decision threshold of 0.01 and the default 0.5 for men.

| Female patients | Recall | ROC-AUC |
|---|---|---|
| Baseline | 76.9% | 0.933 |
| Final | 84.6% | 0.935 |

The recall gap between men and women falls from 17.5 to 7.5 points. See the report for the full table.

## Notes and limitations

- The test set has 44 women, 13 of them sick, so one patient equals 7.7 points of recall.
- The threshold was chosen after looking at the test results; cross-validation would give a fairer estimate.
- Threshold changes do not alter ROC-AUC; the AUC change comes from SMOTE.
