# Project Questions & Answers

**Project:** Vehicle Loan Default Risk Analysis  
**Author:** [Prakash Poojary](https://github.com/itsprakashpoojary) · [Tableau Dashboard](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)

Every question from the project brief is answered below with the evidence from the notebook
([`notebooks/01_Data_Understanding_and_EDA.ipynb`](../notebooks/01_Data_Understanding_and_EDA.ipynb)).
All percentages are **default rates** (defaulters ÷ customers in that group) unless stated otherwise.

---

## Problem Statement

Financial institutions incur significant losses when vehicle loans default. This has tightened underwriting and raised rejection rates, creating a need for a better credit risk scoring model. This project studies the **determinants of vehicle loan default** using one dataset of **41 attributes**, and uses the findings to build a model that predicts potential defaulters.

**Target variable:** `loan_default` (`1` = defaulted on the first EMI, `0` = did not).

## Contents

| Part | Questions |
|------|-----------|
| [Importing, Understanding & Inspecting Data](#part-1--importing-understanding-and-inspecting-data) | Q1 – Q3 |
| [Performing EDA](#part-2--performing-eda) | Q4 – Q9 |
| [Performing EDA and Modeling](#part-3--performing-eda-and-modeling) | Q1 – Q6 |
| [Dashboarding](#part-4--dashboarding) | Q7 – Q8 |

---

# Part 1 — Importing, Understanding and Inspecting Data

## Question 1: Perform preliminary data inspection and report the findings on the structure of the data, missing values, duplicates, etc.

**Answer**

| Check | Finding |
|-------|---------|
| Records | **233,154** |
| Attributes | **41** (34 integer, 4 text, 2 datetime, 1 float) |
| Duplicate rows | **0** |
| Missing values | Only **`Employment.Type`**: **7,661** missing (3.29%). All other columns are complete. |
| Date columns | `Date.of.Birth` and `DisbursalDate` |
| Time-format columns | `AVERAGE.ACCT.AGE` and `CREDIT.HISTORY.LENGTH` are stored as text such as `"1yrs 9mon"` and had to be converted to months |

The dataset is clean in terms of duplicates and completeness, so most of the preparation effort goes into renaming, converting formats and creating useful groupings.

---

## Question 2: Variable names may not follow Python identifier naming, so change the variable names accordingly.

**Answer**

The raw names mix styles (`Date.of.Birth`, `PERFORM_CNS.SCORE`, `PRI.NO.OF.ACCTS`, `NO.OF_INQUIRIES`, `UniqueID`). Dots are not valid in Python identifiers, so a `to_snake_case()` function was written. It:

1. separates acronyms from words, and lower-case/digits from upper-case letters,
2. replaces dots, spaces and special characters with underscores,
3. lower-cases everything.

All **41 columns** were converted, for example:

| Original | New |
|----------|-----|
| `UniqueID` | `unique_id` |
| `Current_pincode_ID` | `current_pincode_id` |
| `Date.of.Birth` | `date_of_birth` |
| `Employment.Type` | `employment_type` |
| `PERFORM_CNS.SCORE` | `perform_cns_score` |
| `PRI.NO.OF.ACCTS` | `pri_no_of_accts` |
| `NO.OF_INQUIRIES` | `no_of_inquiries` |

**Validation:** 41 original → 41 new names, **0 invalid identifiers, 0 duplicate names.**

---

## Question 3: The data might contain missing values, so exploration should also lead to strategies to fill them in.

**Answer**

Only `employment_type` had missing values (7,661 rows, 3.29%). Before choosing a strategy, the default rate of the missing group was compared with the rest:

| Group | Records | Defaulters | Default rate |
|-------|--------:|-----------:|-------------:|
| Employment type available | 225,493 | 48,967 | **21.72%** |
| Employment type missing | 7,661 | 1,644 | **21.46%** |

**Strategy chosen:** replace missing values with a separate category **`"Unknown"`**.

**Why:** the default rates are nearly identical, so the missing records do not behave differently, and the true employment type is unknown. Creating a new category keeps all 233,154 records and avoids guessing (for example, assigning everyone to the most common type would invent information). After treatment, missing values = **0**.

---

# Part 2 — Performing EDA

## Question 4: Provide the statistical description of the quantitative variables.

**Answer**

`describe()` was run on 21 quantitative variables. The main ones:

| Variable | Mean | Std | Min | Median | Max |
|----------|-----:|----:|----:|-------:|----:|
| `disbursed_amount` | 54,357 | 12,971 | 13,320 | 53,803 | 990,572 |
| `asset_cost` | 75,865 | 18,945 | 37,000 | 70,946 | 1,628,992 |
| `ltv` (%) | 74.75 | 11.46 | 10.03 | 76.80 | 95.00 |
| `perform_cns_score` | 289.46 | 338.37 | 0 | 0 | 890 |
| `pri_no_of_accts` | 2.44 | 5.22 | 0 | 0 | 453 |
| `pri_overdue_accts` | 0.157 | 0.549 | 0 | 0 | 25 |
| `sec_no_of_accts` | 0.059 | 0.627 | 0 | 0 | 52 |
| `new_accts_in_last_six_months` | 0.38 | 0.96 | 0 | 0 | 35 |
| `delinquent_accts_in_last_six_months` | 0.10 | 0.38 | 0 | 0 | 20 |
| `no_of_inquiries` | 0.21 | 0.71 | 0 | 0 | 36 |

**Observations**

- Loan amounts, asset cost and LTV look reasonable and fairly symmetric (disbursed amount is typically ~₹47k–60k; LTV centres around 75%).
- Most credit-history variables are **heavily right-skewed with a median of 0**: over half of customers have **no bureau score and no prior accounts**.
- Some columns have extreme outliers (e.g. `pri_sanctioned_amount` up to ₹1,000,000,000, and `pri_current_balance` has negative values down to −₹6.68 million). These should be treated with care in modeling.

---

## Question 5: Explain how the target variable is distributed overall.

**Answer**

| Customer type | Count | Percentage |
|---------------|------:|-----------:|
| Non-defaulters (0) | 182,543 | **78.29%** |
| Defaulters (1) | 50,611 | **21.71%** |

About **1 in 5 loans defaults** on the first EMI. The target is **imbalanced** (roughly 78 : 22), which is important later: a model that predicts "no default" for everybody would be right ~78% of the time while being useless for finding defaulters.

![Target distribution](../images/01_target_distribution.png)

---

## Question 6: Study the distribution of the target variable across categories like branch, city, state, supplier, manufacturer, etc.

> **Note on "city":** the dataset has no city column. The closest geographic fields are `state_id` and `current_pincode_id`, so those were analysed.

**Answer**

| Category | Groups | Highest default rate | Lowest default rate | Key insight |
|----------|-------:|----------------------|---------------------|-------------|
| **Branch** | 82 | Branch **251: 34.39%** (3,844 customers), 254: 32.43%, 97: 31.36% | Branch **152: 13.34%** (4,933), 8: 13.70%, 17: 14.74% | Branch performance varies **more than 2.5×** (13% to 34%) |
| **State** | 22 | State **13: 30.66%** (17,884), 14: 27.59%, 2: 27.14%, 12: 26.56% | State 22: 11.84% (only 76 customers), 20: 17.30%, 10: 17.56% | Largest state (4, 44,870 customers) sits near average at 20.78% |
| **Manufacturer** | 11 | **48: 27.25%** (16,710), 45: 22.85% (56,626) | 86: 20.46% (109,534, the largest) | Manufacturer 153 shows 33.3% but has only **12** customers, so it is not reliable |
| **Supplier** | 2,953 | Many suppliers show 100% or 0% | – | Most of those have only 1–3 customers, so they are statistical noise. Among the biggest suppliers, **18317 has 33.66%** (1,432 customers) while **14375 has only 11.71%** (1,119) |
| **Pincode** | 6,698 | Pincodes 2943 (33.93%) and 2989 (32.23%) among the busiest | – | Same small-sample issue as suppliers |

**Takeaway:** location and channel matter. Branch and state show real, large differences in default rate, which supports using them as risk factors. For suppliers and pincodes, only groups with a meaningful number of customers should be trusted. This is also why these very high-cardinality IDs were excluded from the model.

---

## Question 7: What are the different employment types in the data? Can a strategy be developed to fill in the missing values? Use pie charts to show the employment types of defaulters and non-defaulters.

**Answer**

**Employment types**

| Employment type | Customers | Share | Non-defaulters | Defaulters | Default rate |
|-----------------|----------:|------:|---------------:|-----------:|-------------:|
| Self employed | 127,635 | 54.74% | 98,578 | 29,057 | **22.77%** |
| Salaried | 97,858 | 41.97% | 77,948 | 19,910 | **20.35%** |
| Unknown (filled) | 7,661 | 3.29% | 6,017 | 1,644 | 21.46% |

**Missing-value strategy:** the 7,661 missing values were assigned to `"Unknown"` (see Part 1, Question 3).

**Insight:** self-employed borrowers are the majority and have a slightly higher default rate (about 2.4 percentage points above salaried borrowers). The difference is small, so employment type alone is a weak signal.

**Pie charts**: employment mix of non-defaulters (left) vs defaulters (right):

![Employment type pies](../images/02_employment_type_pies.png)

---

## Question 8: Has age got anything to do with defaulting? What is the distribution of age for defaulters and non-defaulters?

**Answer**

Age was calculated at the **disbursal date** (accounting for whether the birthday had already occurred).

| Group | Count | Mean | Median | Min | Max |
|-------|------:|-----:|-------:|----:|----:|
| Non-defaulters | 182,543 | 34.13 | 32 | 18 | 69 |
| Defaulters | 50,611 | 33.26 | 31 | 18 | 64 |

**Default rate by age group**

| Age group | Customers | Default rate |
|-----------|----------:|-------------:|
| 18–25 | 55,118 | **23.88%** |
| 26–35 | 86,879 | 21.96% |
| 36–45 | 56,644 | 20.43% |
| 46–55 | 28,480 | 20.05% |
| 56–69 | 6,033 | **18.02%** |

**Conclusion:** yes, age is related to default, but modestly. Defaulters are about **one year younger** on average, and the default rate **falls steadily with age**, from 23.9% for the youngest group to 18.0% for the oldest. Younger borrowers have shorter income and credit histories, which is a plausible explanation (an interpretation, not tested in the notebook).

![Age distribution](../images/03_age_distribution.png)
![Default rate by age group](../images/04_default_rate_by_age_group.png)

---

## Question 9: What type of ID was presented by most of the customers for proof?

**Answer**

**Aadhaar** was by far the most common ID.

| ID proof | Customers | Share of all customers |
|----------|----------:|-----------------------:|
| **Aadhaar** | **195,924** | **84.03%** |
| Voter ID | 33,794 | 14.49% |
| PAN | 17,621 | 7.56% |
| Driving licence | 5,419 | 2.32% |
| Passport | 496 | 0.21% |

(The shares add up to more than 100% because a customer can present more than one ID.)

---

# Part 3 — Performing EDA and Modeling

## Question 1: Study the credit bureau score distribution. Compare it for defaulters vs non-defaulters. Explore in detail.

**Answer**

**Summary statistics**

| Group | Mean | Median | 75th percentile | Max |
|-------|-----:|-------:|----------------:|----:|
| Non-defaulters | **299.78** | 15 | 690 | 890 |
| Defaulters | **252.24** | 0 | 610 | 879 |

**Customers with a zero score**

| Group | Customers | Zero score | Share |
|-------|----------:|-----------:|------:|
| Non-defaulters | 182,543 | 89,898 | 49.25% |
| Defaulters | 50,611 | 27,052 | **53.45%** |

**Default rate by score band**

| Score band | Customers | Default rate |
|------------|----------:|-------------:|
| Zero score | 116,950 | 23.13% |
| 1–300 | 21,611 | 25.15% |
| 301–500 | 8,412 | **28.14%** (highest) |
| 501–650 | 21,147 | 24.39% |
| 651–750 | 39,352 | 17.34% |
| 751–890 | 25,682 | **14.70%** (lowest) |

**Conclusions**

- The distribution is **bimodal**: a huge spike at 0 and a second cluster at higher scores. Half the customers have no usable score.
- Defaulters score lower on average, and **good scores clearly protect**: default falls from 28.1% (301–500) to 14.7% (751–890), almost half.
- Customers with **no score** are not the riskiest group (23.1%). They sit between the weak-score bands and the good-score bands, which is consistent with "no credit history" (an interpretation) rather than "bad credit".

![Credit score distribution](../images/05_credit_score_distribution.png)
![Default rate by credit score](../images/06_default_rate_by_credit_score.png)

---

## Question 2: Explore the primary and secondary account details. Is this information related to the loan default probability?

**Answer**

*Primary accounts* are loans the customer took for personal use; *secondary accounts* are loans where the customer is a co-applicant or guarantor.

**Average values by group**

| Metric | Non-defaulters | Defaulters |
|--------|---------------:|-----------:|
| Primary accounts | 2.54 | 2.09 |
| Primary active accounts | 1.08 | 0.89 |
| Primary overdue accounts | 0.145 | **0.199** |
| Secondary accounts | 0.062 | 0.049 |
| Secondary overdue accounts | 0.0073 | 0.0070 |

**Has an overdue account?**

| Customer has… | Customers | Default rate |
|---------------|----------:|-------------:|
| No primary overdue | 206,879 | 20.98% |
| **Primary overdue** | 26,275 | **27.41%** |
| No secondary overdue | 231,817 | 21.72% |
| Secondary overdue | 1,337 | 20.19% |

**Default rate by number of primary accounts**

| Primary accounts | Default rate |
|------------------|-------------:|
| 0 | 23.13% |
| 1–2 | 21.89% |
| 3–5 | 19.72% |
| 6–10 | 18.78% |
| More than 10 | **16.91%** |

**Default rate by number of secondary accounts:** 0 → 21.78%, 1–2 → 19.04%, 3–5 → 18.89%, 6–10 → 18.21%, >10 → 18.75%.

**Conclusion**

- **Yes, primary account information is related to default.** A past **primary overdue** account raises default risk by ~6.4 percentage points (27.4% vs 21.0%).
- Customers with **more existing accounts default less**, a sign of an established, repayment-proven credit history. Customers with no accounts are the riskiest in this view.
- **Secondary accounts show little relationship** (the overdue flag even points the opposite way), and only 1,337 customers have a secondary overdue account, so this evidence is weak.

![Primary accounts vs default rate](../images/07_default_rate_by_primary_accounts.png)

---

## Question 3: Is there a difference between the sanctioned and disbursed amount of primary and secondary loans? Study the difference with appropriate statistics and graphs.

**Answer**

Difference = **sanctioned amount − disbursed amount**.

| Loan type | No difference | Positive (sanctioned > disbursed) | Negative (disbursed > sanctioned) |
|-----------|--------------:|----------------------------------:|----------------------------------:|
| **Primary** | 219,518 (**94.15%**) | 9,370 (4.02%) | 4,266 (1.83%) |
| **Secondary** | 232,477 (**99.71%**) | 502 (0.22%) | 175 (0.08%) |

**Statistics for customers with a non-zero difference**

| Loan type | Customers | Mean | Median | 25th pct | 75th pct |
|-----------|----------:|-----:|-------:|---------:|---------:|
| Primary | 13,636 | 7,488 | **10,514** | −1,798 | 40,699 |
| Secondary | 677 | 39,924 | **15,001** | −667 | 56,745 |

**Conclusion**

- For the large majority of customers (**94% primary, 99.7% secondary**) the sanctioned and disbursed amounts **match**.
- When they differ, it is usually because the **sanctioned amount is larger** than what was actually disbursed (the median difference is positive), i.e. customers did not draw the full sanctioned limit.
- A small group of **negative differences** exists. The primary column even contains an extreme value of −₹50,000,000 (disbursed far above sanctioned), which is most likely a data-quality issue and explains the very large standard deviation.

![Sanctioned vs disbursed difference categories](../images/13_sanctioned_vs_disbursed_difference_categories.png)
![Non-zero sanctioned vs disbursed differences](../images/14_sanctioned_vs_disbursed_nonzero_differences.png)

---

## Question 4: Do customers who make a higher number of enquiries end up being higher-risk candidates?

**Answer**

**Yes.** Default risk rises steadily with the number of credit enquiries.

| Group | Mean enquiries |
|-------|---------------:|
| Non-defaulters | 0.19 |
| Defaulters | **0.27** |

| Enquiry group | Customers | Defaulters | Default rate |
|---------------|----------:|-----------:|-------------:|
| 0 enquiries | 201,961 | 42,557 | 21.07% |
| 1 enquiry | 22,285 | 5,441 | 24.42% |
| 2 enquiries | 5,409 | 1,491 | 27.57% |
| 3 or more | 3,499 | 1,122 | **32.07%** |

At the individual level, the rate reaches ~38–42% for customers with 5–8 enquiries.

**Conclusion:** frequent credit-seeking is a **red flag**, since customers who apply to many lenders in a short time are often under financial stress. A customer with 3+ enquiries is about **1.5× as likely to default** as one with none. Note that 86.6% of customers have no enquiries, and groups with 10+ enquiries are too small to read reliably.

![Default rate by enquiries](../images/08_default_rate_by_enquiries.png)

---

## Question 5: Is credit history (new loans in the last six months, loans defaulted in the last six months, time since first loan, etc.) a significant factor in estimating the probability of loan default?

**Answer**

**Yes, credit history variables are consistently related to default.** Each of the four dimensions points in a sensible direction:

| Factor | Pattern | Default rate range |
|--------|---------|--------------------|
| **Delinquent accounts in last 6 months** | More delinquencies → **higher** risk | 0: 21.25% → 1: 26.90% → 2: 27.77% → 3: 28.31% → >3: 29.15% |
| **New accounts in last 6 months** | More new accounts → **lower** risk | 0: 22.42% → 1–2: 19.59% → 3–5: 17.35% → >5: 17.22% |
| **Average account age** | Older accounts → lower risk | 0 months: 23.17% → 7–12 months: 19.67% → >24 months: 20.12% |
| **Credit history length** | Longer history → lower risk | 0 months: 23.15% → 1–6: 21.66% → 13–24: 20.61% → >24: **19.47%** |

**Averages by group**

| Variable | Non-defaulters | Defaulters |
|----------|---------------:|-----------:|
| Delinquent accounts (6 mo) | 0.091 | **0.123** |
| New accounts (6 mo) | 0.397 | 0.329 |
| Avg account age (months) | 9.11 | 8.20 |
| Credit history length (months) | 16.89 | 13.97 |

**Conclusion**

- **Recent delinquency is the strongest warning sign** in this group (about +8 percentage points for 3+ delinquent accounts).
- Customers with **no credit history (0 months)** are consistently the riskiest of the history groups (~23%), while experienced borrowers with long histories are the safest (~19.5%).
- New accounts are *negatively* associated with default. In this data, having recently obtained credit seems to indicate an established, creditworthy customer.
- The effects are **consistent but modest** (a few percentage points each). The notebook compares rates and averages but does not run a formal significance test, so these should be read as strong associations rather than proven causes.

![New accounts](../images/09_default_rate_by_new_accounts.png)
![Delinquent accounts](../images/10_default_rate_by_delinquent_accounts.png)

---

## Question 6: Perform logistic regression modeling, predict the outcome for the test data, and validate the results using the confusion matrix.

**Answer**

### Model setup

| Step | Detail |
|------|--------|
| Target | `loan_default` |
| Features | **34** (30 numeric + 4 categorical: `branch_id`, `state_id`, `manufacturer_id`, `employment_type`) |
| Excluded | `current_pincode_id` (6,698 values), `employee_code_id` (3,270), `supplier_id` (2,953), because these high-cardinality IDs would create thousands of sparse dummy columns |
| Split | Stratified **80 / 20**: 186,523 train / 46,631 test (both keep the 21.7% default rate) |
| Preprocessing | `StandardScaler` for numeric features, `OneHotEncoder` for categorical, wrapped in a scikit-learn `Pipeline` |
| Algorithm | `LogisticRegression(max_iter=1000)` |

### Step 1: Baseline model (threshold 0.5)

**Confusion matrix on the test data**

|  | Predicted: No default | Predicted: Default |
|--|---:|---:|
| **Actual: No default** | 36,423 (TN) | 86 (FP) |
| **Actual: Default** | 10,056 (FN) | 66 (TP) |

Accuracy **78.25%** · Precision **0.434** · Recall **0.0065** · F1 **0.013**

**Why accuracy is misleading:** the model flagged only 152 customers as defaulters. It looks "accurate" because 78% of customers don't default anyway, but it **misses 99.3% of real defaulters**. Predicted probabilities mostly sit between 0.1 and 0.4, so a 0.5 cut-off almost never triggers.

### Step 2: Changing the threshold

| Threshold | Predicted defaulters | Precision | Recall | F1 |
|----------:|---------------------:|----------:|-------:|---:|
| 0.5 | 152 | 0.434 | 0.007 | 0.013 |
| 0.4 | 1,113 | 0.432 | 0.048 | 0.086 |
| 0.3 | 7,506 | 0.359 | 0.267 | 0.306 |
| **0.2** | 26,080 | 0.283 | **0.728** | **0.407** |
| 0.1 | 43,019 | 0.228 | 0.971 | 0.370 |

**Ranking quality:** ROC-AUC **0.6506** and PR-AUC **0.324** (the no-skill baseline for PR-AUC is the default rate, 0.217). The model ranks customers **better than random, but not strongly**.

![ROC and PR curves](../images/11_roc_and_pr_curves.png)

### Step 3: Class-weight balancing

`class_weight="balanced"` gives the minority class (defaulters) more importance during training.

|  | Predicted: No default | Predicted: Default |
|--|---:|---:|
| **Actual: No default** | 21,000 (TN) | 15,509 (FP) |
| **Actual: Default** | 3,552 (FN) | 6,570 (TP) |

| Metric | Baseline | Balanced |
|--------|---------:|---------:|
| Accuracy | 0.7825 | 0.5912 |
| Precision | 0.4342 | 0.2976 |
| **Recall** | 0.0065 | **0.6491** |
| **F1-score** | 0.0128 | **0.4081** |
| ROC-AUC | 0.6506 | 0.6504 |
| PR-AUC | – | 0.3233 |

![Baseline vs balanced](../images/12_baseline_vs_balanced_model.png)

### Step 4: Choosing the threshold without touching the test data

To avoid selecting the threshold on the test set, 20% of the training data was held out as a **validation set** (149,218 train / 37,305 validation). The balanced model was scored there:

| Threshold | Precision | Recall | F1 |
|----------:|----------:|-------:|---:|
| 0.10 | 0.217 | 0.999 | 0.357 |
| 0.20 | 0.220 | 0.992 | 0.360 |
| 0.30 | 0.230 | 0.960 | 0.371 |
| 0.40 | 0.251 | 0.867 | 0.390 |
| **0.50** | **0.293** | 0.636 | **0.401** |

The **best F1 is at 0.50**, so the final model is the **balanced logistic regression at threshold 0.5**.

### Final result (test data)

| Metric | Value |
|--------|------:|
| Defaulters correctly caught (recall) | **65%** (6,570 of 10,122) |
| Precision | 30% |
| F1-score | 0.41 |
| ROC-AUC | 0.65 |

### Conclusion

- Logistic regression works as a **baseline risk-screening model**: it catches about two-thirds of defaulters.
- The price is many **false alarms** (15,509 good customers flagged), so precision is only 30%. Whether that is acceptable depends on the **cost of a missed defaulter vs the cost of rejecting a good customer**.
- A ROC-AUC of ~0.65 means the available features carry **limited predictive signal** with a linear model. Tree-based models (Random Forest, XGBoost / LightGBM), better encoding of high-cardinality IDs and cost-based thresholds are the natural next steps.

---

# Part 4 — Dashboarding

## Question 7: Visualize the data using Tableau to help users explore the data and understand it better.

**Answer**

An interactive dashboard, **VEHICLE LOAN DEFAULT RISK ANALYSIS**, was built in Tableau from the analysis dataset exported by the notebook (233,154 rows).

**[Open the live dashboard on Tableau Public](https://public.tableau.com/app/profile/prakash.poojary1571/viz/shared/2FFJ4MQQF)**

**KPI cards**

| KPI | Purpose |
|-----|---------|
| Total Loan Applications | Size of the portfolio |
| Total Defaulters | Number of first-EMI defaulters |
| Default Rate | Headline risk metric |
| Average Loan Amount | Typical ticket size |

**Charts**

| Chart | Shows |
|-------|-------|
| Default Distribution (pie) | Defaulters vs non-defaulters |
| Default Rate by Age | Risk across age groups |
| Default Rate by Employment | Salaried vs self-employed vs unknown |
| Default Rate by Credit Score | Risk across bureau-score bands |
| Default Rate by Credit Enquiries | Risk vs 0 / 1 / 2 / 3+ enquiries |
| Default Rate by Overdue Accounts | Risk with vs without a primary overdue account |

The workbook also contains **Default Rate by State** (with a state filter) and **Disbursed Amount vs LTV** (scatter), plus a loan-default filter for drilling into groups.

**How it helps users:** they can see portfolio size and risk at a glance, then compare which customer segments carry the highest default rate, which is the same story the Python analysis tells, in an interactive form.

---

## Question 8: Demonstrate the variables associated with each other and the factors used to build the dashboard.

**Answer**

The dashboard is built around the **target variable `loan_default`** and the factors the EDA showed to be associated with it. The default rate is calculated as the average of `loan_default`.

| Factor on dashboard | Source variable | Association with default |
|---------------------|-----------------|--------------------------|
| Age group | `age` (from date of birth and disbursal date) | Younger → higher default (23.9% → 18.0%) |
| Employment type | `employment_type` | Self employed 22.8% vs salaried 20.3% |
| Credit score band | `perform_cns_score` | 301–500 riskiest (28.1%); 751–890 safest (14.7%) |
| Credit enquiries | `no_of_inquiries` | More enquiries → higher default (21.1% → 32.1%) |
| Overdue accounts | `pri_overdue_accts` (has overdue flag) | Overdue 27.4% vs none 21.0% |
| State | `state_id` | 11.8% to 30.7% across 22 states |
| Disbursed amount vs LTV | `disbursed_amount`, `ltv` | Relationship between loan size and loan-to-value |

**Derived (calculated) fields** created for the dashboard:

- **Credit score band:** Zero Score, 1–300, 301–500, 501–650, 651–750, 751–890
- **Enquiry group:** 0, 1, 2 and 3+ enquiries
- **Age group** and **primary-overdue flag** were prepared in the notebook and exported with the data.

**Overall picture of how the variables relate:** default risk is highest for **younger customers with weak or short credit histories, recent delinquencies, previous overdue accounts and many recent enquiries**, and lowest for **older customers with good bureau scores and long, clean credit histories**. These are the same factors that feed the logistic regression model in Part 3.

---

*Back to the [project README](../README.md).*
