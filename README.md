# What Does the Study of Physics Actually Entail? — Analysis of CLASS Survey Data

An end-to-end statistical analysis of how physics students' attitudes and beliefs change
over a course, using **39,579 pre-instruction and 31,159 post-instruction survey responses**
collected across **494 courses, 120 universities, and 165 instructors**.

This was my final-year dissertation project for a BSc in Physics with Astrophysics. It is,
at its core, a data analysis project: cleaning and matching messy multi-file survey data,
running statistical tests, building regression models with robustness checks, and using
unsupervised methods to find structure in the responses.

## Headline findings

- Student attitudes toward physics declined **slightly but significantly** after instruction
  overall (paired *t* = −17.49, *p* < 0.001, Cohen's *d* = −0.10, N = 32,467 matched pairs).
- The decline was **not uniform**: introductory lab courses showed a negative shift (−0.033),
  while courses beyond the first year showed a small *positive* shift (+0.012); Welch
  *t* = −9.61, *p* < 0.001.
- This course-level difference **survived** controlling for students' baseline attitudes and
  was **robust** to clustering standard errors by both university and instructor.
- PCA and k-means clustering showed students differ not just in *how positive* their attitudes
  are, but in the *pattern* of their beliefs — a single summary score doesn't capture the full picture.

![Mean attitude shift by course level](figures/figure3_2_course_shift_corrected.png)

*Introductory labs show a negative shift; courses beyond the first year show a small positive
shift. This difference held up after controlling for baseline attitudes and clustering.*

## What this project demonstrates

| Skill | Where it shows up |
|-------|-------------------|
| Data cleaning & joining | Matching pre/post responses across 3 files via anonymised IDs |
| Hypothesis testing | Paired-samples and Welch's *t*-tests, effect sizes |
| Regression modelling | OLS with covariates, dummy-coded predictors |
| Robustness analysis | Cluster-robust standard errors, residual diagnostics |
| Dimensionality reduction | PCA on a standardised 62-item response matrix |
| Unsupervised learning | k-means clustering of the belief space |
| Communication | A 9,400-word writeup translating statistics into findings |

## Tools

Python — pandas, NumPy, scikit-learn, statsmodels, Matplotlib.

## Repository structure

```
notebooks/
  01_data_preparation.ipynb   Load files, match pre/post, attach course metadata
  02_attitude_shifts.ipynb    Centred attitude score, overall shift, paired t-test
  03_regression.ipynb         Course-type comparison, OLS + clustered SEs, diagnostics
  04_pca_clustering.ipynb     PCA on the response matrix, k-means belief clusters
  05_theme_analysis.ipynb     University/instructor variation, theme-based shifts
figures/                      Exported charts referenced above and in the report
report/                       Full dissertation (PDF)
```

## The data

This project uses the publicly available Colorado Learning Attitudes about Science Survey
(CLASS) dataset, shared by Aiken & Lewandowski (2021). The raw data is **not redistributed
here** — it should be obtained from the original source:

> Aiken, J. M. & Lewandowski, H. J. (2021). Data sharing model for physics education research
> using the 70,000 response CLASS for experimental physics dataset.
> *Physical Review Physics Education Research*, 17(2), 020115.

## A note on method

The "attitude score" used here is a simplified centred summary measure (Likert responses
shifted to a −2 to +2 scale and averaged), not the official CLASS favourable-response scoring.
It was chosen as a transparent, continuous outcome variable for the shift analysis. The PCA
and clustering results are exploratory and descriptive rather than a definitive taxonomy of
student beliefs — see the report for full discussion of limitations.
