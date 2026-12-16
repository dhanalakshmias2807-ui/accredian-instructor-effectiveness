# Instructor Effectiveness Modeling (EdTech)

My solution to the Accredian Data Science & AI Content Specialist internship assignment.

**Goal:** define what makes an instructor effective, combine batch-level data into one row per instructor, and predict Low / Medium / High effectiveness tiers.

## What I did
- **EDA:** distributions, correlations, capped values, course differences
- **Effectiveness score:** course-adjusted learning outcomes (score improvement 40%, retention 30%, quiz 15%, feedback 15%)
- **Aggregation:** mean, std and shrinkage for instructors with few batches
- **Model:** Logistic Regression and Random Forest with 5-fold stratified CV (Random Forest macro F1 about 0.74, baseline 0.17)
- **Interpretation:** feedback response rate and forum activity were the strongest signals; limitations and ethics discussed

## How to run
Open `Dhanalakshmi_AS_Instructor_Effectiveness.ipynb` in Jupyter or Google Colab and run all cells.
The dataset is provided by Accredian and is not included in this repo; the notebook loads it from the shared sheet link.

**Tools:** Python, pandas, numpy, scikit-learn, matplotlib, seaborn

Dhanalakshmi A S, BTech AIML, S-VYASA Bengaluru
