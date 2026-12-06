
# Consumer Lending Risk Analysis

## Project Overview

The objective of this project is to analyze consumer lending data and identify factors associated with loan repayment difficulties.

Financial institutions face challenges when evaluating loan applications because applicants have different financial backgrounds, income levels, employment histories and credit profiles.

This project uses Exploratory Data Analysis (EDA) and Statistical Hypothesis Testing to understand customer patterns, compare applicants with and without repayment difficulties, and generate useful business insights.

## Problem Statement

The main goal is to understand which applicant characteristics are associated with loan repayment difficulties.

The analysis focuses on:
- Applicant demographic information
- Income and financial details
- Employment information
- Previous loan history
- External risk scores
- Factors associated with repayment difficulties

## Dataset Description

The project uses three datasets:

| Dataset | Description |
|---|---|
| Applicants | Applicant demographic, financial and repayment information |
| Previous Loans | Historical loan application information |
| Metadata | Descriptions of dataset columns |

The datasets are connected using the applicant identifier `SK_ID_CURR`.

**Target Variable:**
- `TARGET = 0`: No recorded repayment difficulty.
- `TARGET = 1`: Repayment difficulty.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Project Workflow

### Phase 1: Data Understanding
- Loaded the datasets.
- Examined dataset dimensions.
- Checked column names and data types.
- Reviewed summary statistics.
- Understood the target variable.

### Phase 2: Data Cleaning
- Identified missing values.
- Checked potential outliers using the IQR method.
- Investigated the special value in `DAYS_EMPLOYED`.
- Removed selected highly missing and redundant columns.
- Checked duplicate records and constant columns.
- Preserved meaningful missing values.

### Phase 3: Feature Engineering

Created the following new features:

| Feature | Description |
|---|---|
| AGE_YEARS | Applicant age in years |
| EMPLOYMENT_YEARS | Employment duration in years |
| CREDIT_INCOME_RATIO | Credit amount compared with income |
| ANNUITY_INCOME_RATIO | Annuity amount compared with income |
| CREDIT_GOODS_RATIO | Credit amount compared with goods price |
| INCOME_PER_PERSON | Income divided by family members |

### Phase 4: Univariate Analysis
- Analyzed target distribution.
- Examined age and employment duration.
- Studied income and financial ratios.
- Used summary statistics and distribution plots.

### Phase 5: Bivariate Analysis
- Compared age across target groups.
- Compared employment duration across target groups.
- Analyzed external risk scores against repayment difficulty.
- Studied differences between defaulters and non-defaulters.

### Phase 6: Multivariate Analysis
- Examined relationships among selected numerical variables.
- Used correlation heatmaps.
- Studied age and income groups together using a heatmap.

### Phase 7: Statistical Hypothesis Testing

Performed the following statistical tests:

1. Two-sample t-test
2. Chi-square test of association
3. One-sample t-test
4. Two-sample t-test for applicant income
5. One-way ANOVA

A significance level of 0.05 was used for the hypothesis tests where applicable.

## Key Findings

- Approximately 91.85% of applicants belonged to TARGET = 0.
- Approximately 8.15% of applicants belonged to TARGET = 1.
- Applicants with repayment difficulties were younger on average.
- The repayment-difficulty group had fewer employment years on average.
- External risk-score variables had lower average values among applicants with repayment difficulties.
- Education category showed a statistically significant association with TARGET in the reported chi-square test.
- The two-sample income test did not show a statistically significant difference in average income between the two target groups.
- ANOVA indicated differences in average income across education categories.

## Business Insights

- Applicant age and employment history can be considered along with other financial indicators during risk assessment.
- External risk scores may provide useful information for understanding repayment risk.
- High credit-to-income ratios may require additional review.
- Statistical findings can support further investigation and better-informed lending decisions.

These findings represent associations and do not establish cause and effect.

## Project Structure

```text
Credit-Risk-Analysis/
│
├── Credit_Risk_Analysis.ipynb
├── credit_risk_applicants_cleaned.csv
├── credit_risk_previous_loans_cleaned.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Make sure the required dataset files are available at the paths used in the notebook.
5. Run the notebook cells sequentially.

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

## Conclusion

This project demonstrates how data cleaning, feature engineering, exploratory data analysis and statistical hypothesis testing can be used to understand consumer lending data.

The analysis identifies patterns associated with repayment difficulties and provides business insights that can support further credit-risk analysis.

---

**Project Category:** Data Analytics / Exploratory Data Analysis  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy
