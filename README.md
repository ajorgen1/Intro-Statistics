# Introduction to Statistics
**BIS 215 — University of Washington Bothell**

An applied introductory statistics course taught in R using Jupyter notebooks in Google Colab. The course covers descriptive statistics, probability distributions, and regression modeling using real datasets. Students read *OpenIntro Statistics* alongside the notebooks.

---

## Getting Started

**Option 1 — Google Colab (recommended)**
1. Open any notebook directly in [Google Colab](https://colab.research.google.com/)
2. All required packages are installed within each notebook — no local setup needed

**Option 2 — Local**
1. Install [R](https://cran.r-project.org/) and [Anaconda](https://www.anaconda.com/download)
2. Install the IRkernel to run R notebooks in Jupyter:
   ```r
   install.packages('IRkernel')
   IRkernel::installspec()
   ```
3. Open any notebook in Jupyter or VS Code with the R extension

**Dependencies:** ggformula, ggplot2, caret. Each notebook installs what it needs at the top.

---

## Repository Structure

```
Lecture_*.ipynb     Lecture notebooks with in-class exercises
Homework_*.ipynb    Homework assignments mirroring each lecture
Introduction_to_Statistics_Modeling_Project.ipynb   Capstone project
```

---

## Notebooks

### Lectures

| Notebook | Topics |
|----------|--------|
| Lecture 1 — Intro to Statistics and Data in R | R basics, vectors, data frames, loading CSVs, `head()`, `dim()`, `summary()` |
| Lecture 2 — Data in R | Data types, indexing, filtering, the Wine dataset |
| Lecture 3 — Data Organization and Functions in R | Writing functions, data cleaning, `stringr`, `lubridate` |
| Lecture 4 — Distributions for Datasets | Histograms with `ggformula`, mean, median, variance, standard deviation, IQR, outliers |
| Lecture 5 — Distributions for Populations | Normal, F, and Binomial distributions; `rnorm()`, `rbinom()`, `rf()`; Law of Large Numbers; sampling methods |
| Lecture 6 — Linear Regression Models Part 1 | Null models, RSE, simple linear regression with `lm()`, model comparison |
| Lecture 7 — Linear Regression Models Part 2 | Correlation, R², correlation matrices, Simpson's Paradox, `ggplot2` scatter plots |
| Lecture 8 — Multiple Linear Regression & Hypothesis Tests | Multiple regression, backward selection by p-value, F-distribution, the Modeling Cycle |
| Lecture 9 — Binomial & Logistic Regression Models | Logistic regression with `glm()`, `predict()`, accuracy, Bernoulli and Binomial distributions |
| Lecture 10 — More Logistic Regression & Confusion Matrices | Confusion matrices with `caret`, sensitivity, specificity, balanced accuracy, cutoff probabilities |

### Homework

Each homework mirrors the corresponding lecture. Students complete fill-in-the-blank exercises and write code on real datasets before submitting answers in Canvas.

| Notebook | Key Exercises |
|----------|---------------|
| HW 1 — Intro to Statistics and Data in R | Loading datasets, `dim()`, `head()`, sample vs. population |
| HW 2 — Data in R | Indexing, filtering, variable types, the Wine dataset |
| HW 3 — Data Organization and Functions in R | Writing R functions, data cleaning |
| HW 4 — Distributions for Datasets | Titanic dataset: histograms, mean, median, IQR, standard deviation, MSFT stock volatility |
| HW 5 — Distributions for Populations | Sampling from Normal, F, and Binomial distributions; Law of Large Numbers |
| HW 6 — Linear Regression Models Part 1 | Null models and simple linear regression on Iris and Titanic datasets; RSE comparison |
| HW 7 — Linear Regression Models Part 2 | Correlation matrices on Iris and Wine datasets; R²; Simpson's Paradox |
| HW 8 — Multiple Linear Regression & Hypothesis Tests | Multiple regression and backward selection on Iris and Wine datasets |
| HW 9 — Binomial & Logistic Regression Models | Binomial probability, logistic regression on Titanic, backward selection, `predict()` |

### Capstone Project

`Introduction_to_Statistics_Modeling_Project.ipynb` — Students use the [UCI Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease) to build a logistic regression model for use in a primary care setting. The project follows the full Modeling Cycle: introduction and background research, EDA, data preparation, model development (null, full, and pared models), confusion matrix analysis, and example predictions for hypothetical patients.

---

## Datasets

| Dataset | Used In |
|---------|---------|
| Iris (built-in R) | HW 6, HW 7, HW 8 |
| Titanic | HW 4, HW 6, HW 9 |
| Wine | HW 2, HW 7, HW 8 |
| MSFT stock prices | HW 4 |
| UCI Heart Disease | Capstone Project |
| UCI Chronic Kidney Disease | Lecture 10 |

Most datasets are loaded directly from public URLs within the notebooks.

---

## Author

Andrew D. Jorgenson — ajorgen1@gmail.com