# 🚗 Vehicle Loan Default Risk Analysis

> End-to-end analysis of **233,154 vehicle loans** to understand who defaults on their **first EMI**, built with **Python (Pandas, Matplotlib, scikit-learn)** and an interactive **Tableau** dashboard.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Modeling-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Tableau](https://img.shields.io/badge/Tableau-Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**🔗 Live Tableau dashboard:** [Vehicle Loan Default Risk Analysis on Tableau Public](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)

---

## 📌 Business Problem

Lenders lose money when a borrower misses the very first EMI. This project answers:

- How big is the default problem, and where is it concentrated (state, branch, manufacturer, supplier)?
- Which **borrower characteristics** (age, employment, credit score, enquiries, credit history) are associated with higher default?
- Can a baseline **logistic regression** model flag high-risk applicants, and how well does it do?

**Target variable:** `loan_default` – `1` if the customer defaulted on the first EMI, else `0`.

📋 **Every question from the project brief is answered in detail here: [Project Questions & Answers](docs/PROJECT_QUESTIONS_AND_ANSWERS.md)**

| Part | Questions covered | Jump to |
|------|-------------------|---------|
| Importing, Understanding & Inspecting Data | Data inspection, variable renaming, missing-value strategy | [Q1–Q3](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-1--importing-understanding-and-inspecting-data) |
| Performing EDA | Statistics, target distribution, branch/state/supplier/manufacturer, employment, age, ID proof | [Q4–Q9](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-2--performing-eda) |
| Performing EDA and Modeling | Credit score, accounts, sanctioned vs disbursed, enquiries, credit history, logistic regression | [Q1–Q6](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-3--performing-eda-and-modeling) |
| Dashboarding | Tableau dashboard and the variables behind it | [Q7–Q8](docs/PROJECT_QUESTIONS_AND_ANSWERS.md#part-4--dashboarding) |

---

## 📊 Key Findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | **Class imbalance:** about 1 in 5 loans defaults | 50,611 defaulters (**21.71%**) vs 182,543 non-defaulters |
| 2 | **Geography matters** | State 13 has the highest default rate (**30.66%**); branch 251 reaches **34.39%** |
| 3 | **Younger borrowers default more** | 18–25 → **23.88%**, falling steadily to **18.02%** for 56–69 |
| 4 | **Self-employed borrowers are slightly riskier** | Self employed **22.77%** vs Salaried **20.35%** |
| 5 | **Better bureau score → lower default** | 751–890 band: **14.70%** vs 301–500 band: **28.14%** |
| 6 | **Half of customers have no bureau score** | 116,950 customers (~50%) have a score of 0 and a **23.13%** default rate |
| 7 | **More credit enquiries → higher risk** | 0 enquiries: **21.07%**, 3+ enquiries: **32.07%** |
| 8 | **Past delinquency is a warning sign** | Customers with a primary overdue account default at **27.41%** vs **20.98%** |
| 9 | **Longer credit history → lower risk** | No history: **23.15%** vs 24+ months: **19.47%** |
| 10 | **Aadhaar is the most common ID proof** | Presented by **84.03%** of customers |

### Model result (Logistic Regression)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|-------|---------:|----------:|-------:|---:|--------:|
| Baseline (threshold 0.5) | 0.7825 | 0.4342 | 0.0065 | 0.0128 | 0.6506 |
| Class-weight balanced | 0.5912 | 0.2976 | **0.6491** | **0.4081** | 0.6504 |

**Honest takeaway:** the baseline model reaches 78% accuracy only by predicting almost everyone as a non-defaulter (recall 0.65%), so accuracy is misleading on this imbalanced data. Balancing the classes catches **65% of defaulters** at the cost of more false alarms. A ROC-AUC of ~0.65 shows the features carry *some* signal, but a plain logistic regression is a baseline, not a production credit-scoring model. Next steps are listed below.

---

## 🖼️ Selected Visuals

| | |
|---|---|
| ![Target distribution](images/01_target_distribution.png) | ![Default rate by age group](images/04_default_rate_by_age_group.png) |
| ![Default rate by credit score](images/06_default_rate_by_credit_score.png) | ![Default rate by enquiries](images/08_default_rate_by_enquiries.png) |
| ![ROC and PR curves](images/11_roc_and_pr_curves.png) | ![Baseline vs balanced](images/12_baseline_vs_balanced_model.png) |

> 💡 **Add your Tableau dashboard screenshot** at `images/dashboard_preview.png` and uncomment the line below in this README.
>
> <!-- ![Tableau dashboard](images/dashboard_preview.png) -->

---

## 🧭 Project Workflow

1. **Data understanding & inspection** – shape, dtypes, missing values, duplicates
2. **Data cleaning** – standardised 41 column names to `snake_case`; handled missing `employment_type` (3.29%) by creating an `Unknown` category after confirming its default rate (21.46%) was close to the rest (21.72%)
3. **Feature engineering** – customer age at disbursal, age groups, credit-score bands, account/enquiry groupings, sanctioned-vs-disbursed differences, credit age and history converted to months
4. **Exploratory data analysis** – default rate by state, branch, supplier, manufacturer, pincode, employment, age, ID proof, bureau score, account behaviour, enquiries and credit history
5. **Modeling** – logistic regression with a preprocessing pipeline, stratified train/test split, threshold analysis, ROC-AUC / PR-AUC, class-weight balancing and validation-set threshold selection
6. **Dashboarding** – interactive Tableau dashboard built on the exported analysis dataset

---

## 🗂️ Repository Structure

```text
vehicle-loan-default-risk-analysis/
│
├── data/
│   ├── data.csv.gz               # Raw loan dataset, gzip-compressed (233,154 rows x 41 columns)
│   ├── Data_Dictionary.xlsx      # Description of every variable
│   └── README.md                 # Data notes
│
├── notebooks/
│   └── 01_Data_Understanding_and_EDA.ipynb   # Cleaning, EDA and logistic regression
│
├── tableau/
│   ├── Vehicle_Loan_Default_Risk_Analysis.twb  # Tableau workbook (12 sheets, 1 dashboard)
│   └── README.md                 # How to open / reconnect the data
│
├── images/                       # Charts used in the README and Q&A document
├── docs/
│   ├── PROJECT_QUESTIONS_AND_ANSWERS.md   # Every project question with its answer
│   └── data_dictionary.md        # Readable data dictionary
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/itsprakashpoojary/vehicle-loan-default-risk-analysis.git
cd vehicle-loan-default-risk-analysis

# 2. (Recommended) create a virtual environment
python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter and open the notebook
jupyter notebook notebooks/01_Data_Understanding_and_EDA.ipynb
```

The notebook reads `../data/data.csv.gz`, so run it from inside the `notebooks/` folder (Jupyter does this by default).
The final cell exports `tableau/vehicle_loan_analysis.csv`, the file the Tableau workbook is built on.

---

## 📈 Tableau Dashboard

The workbook contains **12 worksheets**. The dashboard, **VEHICLE LOAN DEFAULT RISK ANALYSIS**, combines 9 of them:

- **KPI cards:** Total Loan Applications · Total Defaulters · Default Rate · Average Loan Amount
- **Charts:** Default Distribution · Default Rate by **Age / Employment / Credit Score / Credit Enquiries / Overdue Accounts**

The workbook also includes *Default Rate by State* (with a state filter) and *Disbursed Amount vs LTV* worksheets.

👉 **[View it live on Tableau Public](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)**

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Matplotlib, scikit-learn, openpyxl
- **BI tool:** Tableau (Desktop / Public)
- **Environment:** Jupyter Notebook

---

## 🔮 Possible Improvements

- Try tree-based models (Random Forest, XGBoost / LightGBM) and compare against the logistic regression baseline
- Handle high-cardinality IDs (pincode, branch, supplier) with target or frequency encoding
- Add model explainability (coefficients / SHAP) and probability calibration
- Choose the decision threshold using a business cost matrix (cost of a missed defaulter vs a rejected good customer)
- Package the preprocessing and model as a reusable script or small web app

---

## 👤 Author

**Prakash Poojary**

- GitHub: [@itsprakashpoojary](https://github.com/itsprakashpoojary)
- LinkedIn: [linkedin.com/in/itsprakashpoojary](https://www.linkedin.com/in/itsprakashpoojary)
- Tableau Public: [Prakash Poojary](https://public.tableau.com/app/profile/prakash.poojary1571)

If you found this project useful, consider giving it a ⭐

---

## 📄 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
