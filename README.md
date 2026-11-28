<div align="center">

# Vehicle Loan Default Risk Analysis

### Identifying the drivers of first-EMI default and building a baseline risk-prediction model

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[Live Dashboard](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF) &nbsp;|&nbsp;
[Questions & Answers](docs/PROJECT_QUESTIONS_AND_ANSWERS.md) &nbsp;|&nbsp;
[Analysis Notebook](notebooks/01_Data_Understanding_and_EDA.ipynb) &nbsp;|&nbsp;
[Data Dictionary](docs/data_dictionary.md)

<br>

<a href="https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF">
  <img src="images/dashboard_preview.png" alt="Vehicle Loan Default Risk Analysis Tableau dashboard" width="900">
</a>

<sub>Interactive Tableau dashboard. Click the image to open it on Tableau Public.</sub>

</div>

---

## Executive Summary

Vehicle lenders lose money when borrowers miss their first EMI, which pushes institutions toward stricter underwriting and higher rejection rates. This project analyses **233,154 vehicle loans (41 attributes)** to identify which borrower, credit-history and channel characteristics are associated with default, and evaluates a logistic regression model for flagging high-risk applicants.

| Loans analysed | Attributes | Overall default rate | Defaulters identified by final model | ROC-AUC |
|:---:|:---:|:---:|:---:|:---:|
| 233,154 | 41 | 21.71% | 65% (recall) | 0.65 |

**Headline results**

- About **1 in 5** loans defaults on the first EMI.
- Default risk is highest for **younger borrowers with weak or no credit history, recent delinquencies and multiple recent credit enquiries**.
- Default rate varies widely by **branch (13% to 34%)** and **state (12% to 31%)**.
- A class-balanced logistic regression identifies **65% of defaulters**, which makes it a usable baseline for risk screening. Its modest ROC-AUC shows that stronger models are needed for production use.

---

## Contents

1. [Objectives](#objectives)
2. [Dataset](#dataset)
3. [Methodology](#methodology)
4. [Key Findings](#key-findings)
5. [Modeling Results](#modeling-results)
6. [Implications for Underwriting](#implications-for-underwriting)
7. [Dashboard](#dashboard)
8. [Limitations and Next Steps](#limitations-and-next-steps)
9. [Repository Structure](#repository-structure)
10. [Reproducing the Analysis](#reproducing-the-analysis)
11. [Author](#author)

---

## Objectives

1. Inspect and prepare the data: structure, naming, missing values and duplicates.
2. Quantify how default is distributed across branch, state, manufacturer, supplier, employment type, age and ID proof.
3. Evaluate the relationship between default and credit bureau score, account history, loan amounts, credit enquiries and recent credit behaviour.
4. Build and validate a logistic regression model to predict defaulters.
5. Communicate the findings through an interactive Tableau dashboard.

The full set of project questions, each with its answer, tables and charts, is documented in **[Project Questions & Answers](docs/PROJECT_QUESTIONS_AND_ANSWERS.md)**.

| Section | Coverage | Link |
|---------|----------|------|
| Data Import, Understanding and Inspection | Structure, variable renaming, missing values | [Q1 to Q3](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-1--importing-understanding-and-inspecting-data) |
| Exploratory Data Analysis | Target distribution, geography and channel, employment, age, ID proof | [Q4 to Q9](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-2--performing-eda) |
| EDA and Modeling | Bureau score, accounts, amounts, enquiries, credit history, logistic regression | [Q1 to Q6](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-3--performing-eda-and-modeling) |
| Dashboarding | Tableau dashboard and supporting variables | [Q7 to Q8](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-4--dashboarding) |

---

## Dataset

| Property | Detail |
|----------|--------|
| Records | 233,154 loans |
| Attributes | 41 (customer, loan, branch, bureau and account variables) |
| Target | `loan_default`: 1 if the customer defaulted on the first EMI, otherwise 0 |
| Class balance | 182,543 non-defaulters (78.29%) and 50,611 defaulters (21.71%) |
| Duplicates | None |
| Missing values | `Employment.Type` only: 7,661 records (3.29%) |

The raw file is stored compressed as `data/data.csv.gz`. Variable definitions are in [`docs/data_dictionary.md`](docs/data_dictionary.md).

---

## Methodology

| Stage | Approach |
|-------|----------|
| **Data preparation** | Converted all 41 column names to `snake_case`. Treated missing `employment_type` values as an `Unknown` category, after confirming their default rate (21.46%) was in line with the rest of the data (21.72%). |
| **Feature engineering** | Customer age at disbursal and age groups; credit-score bands; account, enquiry and delinquency groupings; sanctioned-versus-disbursed differences; credit history and account age converted to months. |
| **Exploratory analysis** | Default rate by state, branch, supplier, manufacturer, pincode, employment type, age, ID proof, bureau score, account behaviour, enquiries and credit history. |
| **Modeling** | Logistic regression pipeline (standard scaling and one-hot encoding) on 34 features with a stratified 80/20 split. Evaluated with a confusion matrix, precision, recall, F1, ROC-AUC and PR-AUC. Compared a baseline against a class-weight balanced model and selected the decision threshold on a separate validation set. |
| **Dashboarding** | Built an interactive Tableau dashboard from the exported analysis dataset. |

High-cardinality identifiers (pincode, employee code and supplier) were excluded from the model to avoid thousands of sparse dummy variables.

---

## Key Findings

| Factor | Finding | Default rate |
|--------|---------|--------------|
| **Overall** | Roughly 1 in 5 loans defaults on the first EMI | 21.71% |
| **Branch** | Wide variation across 82 branches | 13.34% (branch 152) to 34.39% (branch 251) |
| **State** | Wide variation across 22 states | State 13 highest at 30.66% |
| **Age** | Risk falls steadily with age | 23.88% (18 to 25) to 18.02% (56 to 69) |
| **Employment** | Self-employed borrowers are slightly riskier | 22.77% vs 20.35% for salaried |
| **Bureau score** | Good scores are clearly protective | 14.70% (751 to 890) vs 28.14% (301 to 500) |
| **No bureau score** | About half of customers have a score of zero | 23.13% across 116,950 customers |
| **Credit enquiries** | Risk rises with enquiries | 21.07% (none) to 32.07% (3 or more) |
| **Overdue accounts** | Past primary delinquency is a warning sign | 27.41% vs 20.98% without |
| **Credit history** | Longer history lowers risk | 23.15% (none) to 19.47% (over 24 months) |
| **ID proof** | Aadhaar is the most common identity document | Presented by 84.03% of customers |

<table>
  <tr>
    <td align="center" width="50%"><img src="images/04_default_rate_by_age_group.png" alt="Default rate by age group"><br><sub><b>Default rate by age group</b></sub></td>
    <td align="center" width="50%"><img src="images/06_default_rate_by_credit_score.png" alt="Default rate by credit score band"><br><sub><b>Default rate by credit score band</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/08_default_rate_by_enquiries.png" alt="Default rate by number of enquiries"><br><sub><b>Default rate by number of enquiries</b></sub></td>
    <td align="center"><img src="images/10_default_rate_by_delinquent_accounts.png" alt="Default rate by delinquent accounts"><br><sub><b>Default rate by recent delinquent accounts</b></sub></td>
  </tr>
</table>

---

## Modeling Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|-------|:-------:|:---------:|:------:|:--------:|:-------:|
| Baseline logistic regression (threshold 0.5) | 0.7825 | 0.4342 | 0.0065 | 0.0128 | 0.6506 |
| **Class-weight balanced (final model)** | 0.5912 | 0.2976 | **0.6491** | **0.4081** | 0.6504 |

**Final model confusion matrix (test set, 46,631 loans)**

|  | Predicted non-default | Predicted default |
|--|:--:|:--:|
| **Actual non-default** | 21,000 | 15,509 |
| **Actual default** | 3,552 | 6,570 |

**Interpretation**

- The baseline reaches 78% accuracy only by predicting almost every customer as a non-defaulter. It captures 0.65% of defaulters, so accuracy is a misleading metric on this imbalanced target.
- The balanced model captures **65% of defaulters (6,570 of 10,122)** and has the best F1-score on the validation set at a 0.5 threshold.
- The trade-off is precision of 30%: many good customers are flagged for review. The right operating point depends on the relative cost of a missed defaulter versus a rejected good customer.
- A ROC-AUC of about 0.65 shows that the available features, used in a linear model, carry limited predictive signal.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/11_roc_and_pr_curves.png" alt="ROC and precision-recall curves"><br><sub><b>ROC and precision-recall curves</b></sub></td>
    <td align="center" width="50%"><img src="images/12_baseline_vs_balanced_model.png" alt="Baseline versus balanced model metrics"><br><sub><b>Baseline versus balanced model</b></sub></td>
  </tr>
</table>

---

## Implications for Underwriting

The findings are associations observed in this dataset, not proof of causation. They suggest the following for a lender:

- **Treat recent delinquency and frequent enquiries as risk flags.** Customers with a primary overdue account (27.4%) or three or more enquiries (32.1%) default at markedly higher rates.
- **Do not equate "no bureau score" with "bad credit".** Half the portfolio has no score and defaults at 23.1%, close to the average. These customers need alternative assessment rather than automatic rejection.
- **Monitor branch and state performance.** Default rates differ by more than 2.5 times across branches, which points to differences in sourcing quality or local conditions worth investigating.
- **Use model scores for prioritisation.** The baseline model is suited to triaging applications for manual review, not to making automatic approval decisions.

---

## Dashboard

The Tableau workbook contains 12 worksheets. The dashboard, **Vehicle Loan Default Risk Analysis**, combines nine of them:

| Component | Content |
|-----------|---------|
| KPI cards | Total Loan Applications, Total Defaulters, Default Rate, Average Loan Amount |
| Charts | Default Distribution; Default Rate by Age, Employment, Credit Score, Credit Enquiries and Overdue Accounts |

The workbook also includes *Default Rate by State* (with a state filter) and *Disbursed Amount vs LTV* worksheets.

**[Open the live dashboard on Tableau Public](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)**

---

## Limitations and Next Steps

**Limitations**

- Linear model with limited predictive power (ROC-AUC about 0.65).
- High-cardinality location, supplier and employee identifiers are not used in the model.
- Credit history fields contain heavy skew and a few extreme values (for example in sanctioned amounts and balances) that were not winsorised.
- Findings describe associations in one dataset and are not tested for causal effects or statistical significance.

**Next steps**

- Compare tree-based models (Random Forest, XGBoost, LightGBM) with the logistic regression baseline.
- Encode high-cardinality identifiers using target or frequency encoding.
- Add explainability (coefficients or SHAP) and probability calibration.
- Select the decision threshold from a business cost matrix.
- Package preprocessing and the model as a reusable script or lightweight application.

---

## Repository Structure

```text
vehicle-loan-default-risk-analysis/
├── data/
│   ├── data.csv.gz                  Raw dataset, compressed (233,154 rows x 41 columns)
│   ├── Data_Dictionary.xlsx         Variable definitions
│   └── README.md
├── notebooks/
│   └── 01_Data_Understanding_and_EDA.ipynb   Cleaning, EDA and modeling
├── tableau/
│   ├── Vehicle_Loan_Default_Risk_Analysis.twb   Tableau workbook
│   └── README.md
├── images/                          Charts and dashboard preview
├── docs/
│   ├── PROJECT_QUESTIONS_AND_ANSWERS.md   Project questions with answers
│   └── data_dictionary.md           Readable data dictionary
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## Reproducing the Analysis

```bash
# Clone the repository
git clone https://github.com/itsprakashpoojary/vehicle-loan-default-risk-analysis.git
cd vehicle-loan-default-risk-analysis

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook notebooks/01_Data_Understanding_and_EDA.ipynb
```

The notebook reads `../data/data.csv.gz`, so run it from the `notebooks/` folder (Jupyter does this by default). Its final cell exports `tableau/vehicle_loan_analysis.csv`, the dataset behind the Tableau workbook.

**Tools:** Python, Pandas, NumPy, Matplotlib, scikit-learn, openpyxl, Jupyter Notebook, Tableau.

---

## Author

**Prakash Poojary**

[![GitHub](https://img.shields.io/badge/GitHub-itsprakashpoojary-181717?logo=github&logoColor=white)](https://github.com/itsprakashpoojary)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-itsprakashpoojary-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/itsprakashpoojary)
[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Prakash%20Poojary-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/prakash.poojary1571)

Released under the [MIT License](LICENSE).
