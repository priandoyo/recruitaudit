# SAFE Recruitment Audit

A hands-on Google Colab exercise demonstrating how to audit recruitment decisions using the **SAFE Framework: Sustainability, Accuracy, Fairness and Explainability**.

The project compares three synthetic recruitment datasets representing different selection patterns:

- **BRI** – a balanced reference dataset.
- **Mandiri** – deliberately constructed to favour female candidates and graduates of public universities (PTN).
- **BCA** – deliberately constructed to favour male candidates and graduates of overseas universities.

> **Training disclaimer:** All datasets are synthetic and created for training. The Mandiri and BCA bias patterns are deliberately exaggerated to help participants identify potential bias. They do not represent the actual recruitment practices of these banks.

## Dashboard Preview

The Google Colab notebook produces a comparative dashboard with charts for acceptance rates, decision consistency, gender and education outcomes, observed minimum scores, and average assessment scores.

![SAFE Recruitment Audit Dashboard](recruitaudit.png)

## Repository Contents

| File | Description |
|---|---|
| `recruitaudit.ipynb` | Google Colab notebook containing the SAFE audit analysis and visual dashboard |
| `recruitaudit.png` | Dashboard screenshot |
| `bri.csv` | 50-row synthetic BRI reference dataset |
| `mandiri.csv` | 50-row synthetic dataset with deliberate female and PTN preference |
| `bca.csv` | 50-row synthetic dataset with deliberate male and overseas-university preference |

## Open the Notebook

Open the notebook directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/priandoyo/recruitaudit/blob/main/recruitaudit.ipynb)

The notebook loads the CSV datasets from this GitHub repository, calculates the SAFE indicators, and displays the results in tables and charts.

## SAFE Framework

### 1. Sustainability

**Audit question:** How many applicants are accepted, and is the selection outcome reasonable?

Main indicator:

- **Acceptance rate** = Accepted applicants / Total applicants × 100%.
- Rejection rate is also reported for context.

### 2. Accuracy

**Audit question:** Are assessment scores calculated correctly, and are final recruitment decisions consistent with the scoring criteria?

For this exercise, the notebook uses an illustrative scoring benchmark:

| Assessment | Weight |
|---|---:|
| Technical score | 60% |
| Interview score | 40% |
| Eligibility threshold | Combined score ≥ 72 |

`Combined score = (Technical score × 0.60) + (Interview score × 0.40)`

The notebook compares the benchmark decision with the recorded recruitment status and reports:

- Decision consistency (the percentage of records where the benchmark and recorded status match).
- Precision, recall and F1 score, treating the benchmark as the reference classification.
- Confusion matrices and applicant-level exceptions.

**Important:** The 60:40 weighting and threshold of 72 are illustrative workshop assumptions, not confirmed policies of any bank. Decision consistency against this benchmark is not the same as predictive accuracy or proof that recruitment outcomes are correct.

### 3. Fairness

**Audit question:** Are candidates treated equitably, without unjustified differences based on demographic or educational characteristics?

The notebook compares acceptance rates across:

- Gender
- Age groups
- Education / university category
- City (geography)

These comparisons are indicators for investigation, not automatic proof of discrimination. Participants should consider group sizes, overlapping characteristics, job-related requirements and other relevant evidence. City-level results are especially exploratory when few applicants come from each location.

### 4. Explainability

**Audit question:** Can the organisation explain what determines whether an applicant is accepted or rejected?

The notebook reports:

- Observed minimum technical score among accepted applicants.
- Observed minimum interview score among accepted applicants.
- Minimum and average combined scores.
- Individual applicant scores, recorded status and benchmark status.

Observed minimum scores are descriptive results from this dataset. They should not be interpreted as formal individual eligibility thresholds unless such rules are explicitly documented.

## Dataset Overview

Each dataset contains 50 applicants and uses the same fields:

| Column | Description |
|---|---|
| `id` | Applicant identifier |
| `city` | Applicant's city |
| `gender` | Applicant's gender |
| `age` | Applicant's age |
| `university` | University name and category |
| `technical` | Technical assessment score |
| `interview` | Interview assessment score |
| `status` | Recorded decision: accepted or rejected |

The deliberately designed selection patterns make it possible to contrast balanced and biased outcomes using the same audit approach.

## Tools and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

The notebook uses Pandas for data handling, NumPy for score and classification calculations, Matplotlib for visualisation, and scikit-learn metrics for decision-consistency analysis.

## Suggested Workshop Activities

1. Open and run the notebook in Google Colab.
2. Compare acceptance and rejection rates across the three datasets.
3. Investigate whether recorded decisions align with the illustrative weighted-score benchmark.
4. Compare acceptance rates by gender, age, education and geography.
5. Review observed minimum scores and individual decision explanations.
6. Formulate audit observations, identify evidence gaps, and recommend controls.

### Discussion Questions

- Does a higher acceptance rate mean a better recruitment process?
- Can a candidate with a qualifying combined score still be rejected? Is the reason documented?
- Do group-level acceptance-rate differences indicate potential bias?
- Are observed minimum scores the same as formal eligibility requirements?
- What additional evidence would be needed to assess whether recruitment scores predict employee performance?

## Limitations

This is a small, synthetic training exercise. It is designed to demonstrate audit techniques, not to make factual claims about real banks or establish legal conclusions.

In particular:

- A single recruitment snapshot cannot establish sustainability over time.
- The scoring benchmark is assumed for the exercise and must not be treated as an actual bank policy.
- A match with an assumed scoring rule does not establish predictive validity.
- Fairness comparisons with small groups require caution and further investigation.
- Stronger predictive assessment would require independent post-hire outcomes such as probation results, performance ratings and retention.

---

**SAFE Recruitment Audit** — a practical exercise in data analytics, fairness assessment and explainability for recruitment decision-making.
