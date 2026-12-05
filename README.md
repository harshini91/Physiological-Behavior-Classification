# Can Wearable Signals Reveal Patterns in Human Behavior? 🫀📊

### Physiological Behavior Classification | Machine Learning | CS 746 Final Project

What can a heartbeat, a movement sensor, and changes in skin conductance tell us about an observed behavior?

This project explores that question using **physiological features derived from the EMBOA dataset**. The completed pilot combines data validation, exploratory analysis and machine-learning classification. The goal is to build a transparent, reproducible foundation for classifying four annotated behaviors—not to diagnose a medical condition.

## 🔎 At a glance

| Dataset | Current scope |
|---|---|
| Source | EMBOA-derived physiological feature table |
| Observation | `GUT-C01-S02-20210621` |
| Records | **24 annotated behavioral events** |
| Columns | **88** (including event metadata and extracted features) |
| Physiological signals | **HR, EDA, BVP, TEMP, ACC** |
| Target classes | **Makes a Move, Shows a Body Part, Shows Emotions, Sings** |
| Initial quality checks | **0 duplicate rows; 7 missing feature values retained** |
| Project phase | **Completed pilot classification and evaluation** |

> **Why only 24 records?** This repository currently analyzes one observation as a small pilot dataset. Model scores must be interpreted cautiously because the sample is small and contains repeated events from the same observation.

## 📈 Explore the data

### 1. Which behaviors appear most often?
![Number of annotated events by behavior](figures/01_behavior_counts.png)

The 24 events are distributed across four behavior categories. This is the first check before choosing an evaluation strategy.

### 2. How are event-level mean heart rates distributed?
![Distribution of event-level mean heart rate](figures/02_hr_histogram.png)

Each value summarizes a **behavior interval**; this is **not** a histogram of every raw heartbeat.

### 3. How does mean heart rate vary across annotated events?
![Mean heart rate across annotated events](figures/03_hr_over_events.png)

Events are shown by their recorded start times. Lines connect event summaries for readability; they **do not represent a continuous physiological signal**.

### 4. Do the behavior groups show different average heart rates?
![Average event-level heart rate by behavior](figures/04_average_hr_by_behavior.png)

These descriptive differences are exploratory. They are **not** evidence that heart rate alone can reliably identify behavior.

### 5. What is missing?
![Missing feature values by column](figures/05_missing_values.png)

Seven feature values are missing. They remain missing in the cleaned feature table rather than being replaced with invented numbers or zeros.

## 🧪 From signals to predictions

Five sensor groups (HR, EDA, BVP, TEMP and ACC) are combined using early fusion. Of 83 physiological features, 71 remain eligible after excluding 12 duration-related predictors. Event metadata is excluded.

**Validation → Early fusion → Fold-local median imputation → Variance filtering → Scaling → Select up to five features → Classification → Evaluation**

Four stratified folds (seed 42) each contain 18 training and six test events. Preprocessing is fitted only on training data. Model settings are fixed, without hyperparameter tuning.

## 📊 What did the models learn?

| Model | Accuracy | Balanced accuracy | Macro F1 |
|---|---:|---:|---:|
| Dummy | 29.2% | 25.0% | 11.2% |
| Logistic Regression | 45.8% | 50.0% | 37.3% |
| Linear SVM | 50.0% | 53.1% | 43.5% |
| Random Forest | **70.8%** | **68.8%** | **60.0%** |

Scores are means across four folds, as reported in the saved experiment. Random Forest performed best in this pilot; this is not evidence of performance on new participants.

![Model comparison](figures/06_model_comparison.png)

![Out-of-fold confusion matrices](figures/07_confusion_matrices.png)

### Does combining sensors help?

| Input (Logistic Regression) | Macro F1 |
|---|---:|
| HR | 35.0% |
| EDA | 25.4% |
| BVP | 21.7% |
| TEMP | 23.3% |
| ACC | 1.8% |
| Early fusion | 37.3% |

![Fusion comparison](figures/08_fusion_comparison.png)

Fusion modestly improved macro F1 over HR alone, while balanced accuracy remained 50%. This comparison does not establish a fusion benefit for Random Forest.

## 🗂️ Repository guide

```text
.
├── README.md
├── requirements.txt
├── Complete_Progress_Inspection_Cleaning_EDA.ipynb
├── 02_Physiological_Behavior_Classification_ML.ipynb
├── GUT-C01-S02-20210621_advanced_features(1).csv
├── Cleaned_Features_No_Imputation.csv
├── Data_Quality_Audit.csv
├── model_results.csv
├── fusion_results.csv
└── figures/  # 01–08: EDA and ML plots
```

This is the intended project layout. Include the feature data publicly only if its access and redistribution terms permit it.

## 🚀 Reproduce the experiment

Use Python 3.14 (the reported experiment environment) and install dependencies:

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

1. Keep the original feature CSV beside the notebooks.
2. Run `Complete_Progress_Inspection_Cleaning_EDA.ipynb` from top to bottom to generate the cleaned CSV, audit and five EDA plots.
3. Run `02_Physiological_Behavior_Classification_ML.ipynb` to generate the results CSVs and three evaluation plots.
4. Save both notebooks with outputs.

The saved ML experiment reports scikit-learn 1.9.0. Other dependency versions are not pinned; exact environment reproduction is not guaranteed.

## 🧭 Limitations and future work

Only 24 events from one session are available. Random stratification cannot eliminate temporal dependence. Raw sensor synchronization was not independently audited, and no external test set was used. Future work should use independent participants, grouped validation and larger samples. This is not a diagnostic or clinical assessment tool.

## 🛠️ Tools

Python · pandas · NumPy · Matplotlib · scikit-learn · Jupyter Notebook

## 📚 Data source and academic context

[EMBOA project](https://emboa.eu/) — extracted physiological feature table. Consult original dataset documentation for attribution and access conditions.

CS 746 — Perspectives on Data Science, Wichita State University, Fall 2026.

AI assistance: ChatGPT assisted with code development, debugging, report drafting and formatting. Reported experimental scores come from executed notebooks.

---

**Built with curiosity, careful data checks, and a lot of questions about what signals can—and cannot—tell us.** ✨
