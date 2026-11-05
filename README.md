# Can Wearable Signals Reveal Patterns in Human Behavior? 🫀📊

### Physiological Behavior Classification | Exploratory Data Science Project

What can a heartbeat, a movement sensor, and changes in skin conductance tell us about an observed behavior?

This project explores that question using **physiological features derived from the EMBOA dataset**. The current stage focuses on understanding and validating the data **before** training machine-learning models. The goal is to build a transparent, reproducible foundation for classifying four annotated behaviors—not to diagnose a medical condition.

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
| Project phase | **Data inspection, feature-table validation, and exploratory analysis** |

> **Why only 24 records?** This repository currently analyzes one observation as a small pilot dataset. Any later model scores must be interpreted cautiously because the sample is small and contains repeated events from the same observation.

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

## 🧪 What has been done?

- [x] Loaded and inspected the extracted feature dataset
- [x] Reviewed column types, behavior labels, missing values, and duplicates
- [x] Checked event timing and basic feature-table consistency
- [x] Standardized behavior label formatting
- [x] Created beginner-friendly exploratory visualizations
- [x] Exported a reviewed feature table without blanket imputation
- [ ] Investigate model-ready preprocessing and feature selection
- [ ] Train Logistic Regression, Support Vector Machine, and Random Forest baselines
- [ ] Evaluate with leakage-aware cross-validation and macro-averaged metrics
- [ ] Compare models, document limitations, and interpret useful features

**Important:** Feature-table checks are not the same as independently validating raw sensor synchronization or every upstream feature-extraction decision.

## 🗂️ Repository guide

```text
.
├── README.md
├── PDS_Complete_Progress_Inspection_Cleaning_EDA.ipynb
├── GUT-C01-S02-20210621_advanced_features(1).csv
├── PDS_Cleaned_Features_No_Imputation.csv
├── PDS_Data_Quality_Audit.csv
├── figures/
│   ├── 01_behavior_counts.png
│   ├── 02_hr_histogram.png
│   ├── 03_hr_over_events.png
│   ├── 04_average_hr_by_behavior.png
│   └── 05_missing_values.png
└── requirements.txt
```

*The tree shows the current project-package filenames. You can rename the notebook later, but update the filename here too.*

## 🚀 Run the notebook

1. Download or clone this repository.
2. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter Notebook or JupyterLab and open `PDS_Complete_Progress_Inspection_Cleaning_EDA.ipynb`.
4. Keep `GUT-C01-S02-20210621_advanced_features(1).csv` in the same folder as the notebook. The loading cell checks the author's Windows path first, then looks for the local CSV filename.
5. Run cells from top to bottom. The notebook can write `PDS_Cleaned_Features_No_Imputation.csv` to the working directory.

**Tip:** For a portable version, replace the Windows-specific path in the loading cell with `Path("GUT-C01-S02-20210621_advanced_features(1).csv")`.

## 🧭 What's next?

The next phase moves from *describing the data* to *testing whether it can support prediction*:

**Data validation → Feature selection → ML baselines → Cross-validation → Model comparison → Interpretation**

With only one observation, any classification experiment is a **pilot**, not a generalizable assessment of behavior recognition across children. A broader dataset with independent participants would be needed for stronger claims.

## 🛠️ Tools

**Python · pandas · NumPy · Matplotlib · Jupyter Notebook**

Planned ML work will add **scikit-learn** when models are implemented.

## 📚 Data source and research context

The dataset is derived from **EMBOA (Emotion Recognition in Children with Autism)** research materials. This repository uses an extracted physiological feature table; it does not redistribute the complete original multimodal dataset.

For academic reporting, cite the original EMBOA dataset/project documentation and the relevant papers used in your literature review. Check the exact author, year, and publication details against the source documents before adding a formal bibliography.

## ⚠️ Responsible interpretation

This is an exploratory behavioral-classification project, **not an autism or ADHD diagnostic tool**. Physiological features can vary for many reasons, and descriptive plots alone do not establish causation or predictive performance.

---

**Built with curiosity, careful data checks, and a lot of questions about what signals can—and cannot—tell us.** ✨
