# Data Engineering Summary

**English** · [ภาษาไทย](summary_01_05_th.md)

Steps 01–05 define the default target, prepare the Lending Club data, explore default patterns, and build features for modeling.

| Step | What we did | Key result |
| --- | --- | --- |
| [01 · Business Understanding](01_business_understanding.ipynb) | Defined default over the full 36-month loan term using information available at application. Labeled `Fully Paid` as 0 and `Charged Off` or `Default` as 1. | Split by issue year. Fit tuning candidates on 2012, tune on 2013, refit on 2012–2013, validate on 2014, and test on 2015. |
| [02 · Data Acquisition](02_data_acquisition.ipynb) | Converted accepted loans to `loans_raw.parquet` and checked loan IDs, outcome coverage, and missing values. | Found 2,260,668 unique loan IDs and 589,635 loans with 36-month terms issued in 2012–2015, before the final filters. |
| [03 · Data Cleaning](03_data_cleaning.ipynb) | Filtered to individual 36-month loans with known outcomes, standardized dates and categories, and created `default_flag`. | Retained 589,249 loans. Wrote `loans_clean.parquet` for modeling and `loans_outcomes.parquet` for grade and payment analysis. |
| [04 · Exploratory Data Analysis](04_eda.ipynb) | Profiled loans from 2012–2015, then compared default rates by feature, grade, and issue quarter in the 2012–2013 training cohort. | FICO showed the largest default-rate gap among the six numeric features. The heatmap peaked at 21.9% across 6,430 loans with FICO 660–670 and DTI above 23.66% through 34.99%. |
| [05 · Feature Engineering](05_feature_engineering.ipynb) | Built 12 features for affordability, credit history, and borrower stability. Documented 33 source and engineered fields in the feature register. | In the 2012–2013 training cohort, the default rate rose from 10.25% in the lowest loan-to-income group to 16.66% in the highest, a gap of 6.41 percentage points. |

> **Time split (D5)** Loans are split by issue year to mimic using the past to predict the future. Exploration of what relates to default uses only 2012–2013, and 2015 is held back for the final test.

---

## 01 · Business Understanding

**What we did**

1. **Problem statement:** Priced the two kinds of decision error on an illustrative \$10,000 loan at 12% over 36 months.
2. **Default definition:** Mapped each `loan_status` to Good (0), Bad (1), or Exclude.
3. **Time split:** Chose issue years with enough time to mature before the data ends in March 2019, and gave each year one job.
4. **Decisions log:** Recorded decisions D1–D6, which guide every later notebook.

**Cost of a wrong decision**

| Decision | Borrower repays in full | Borrower defaults |
| --- | --- | --- |
| **Approve** | Earn about \$1,957 in interest | Lose about \$5,314 |
| **Decline** | Forgo about \$1,957 in interest | Avoid about \$5,314 in losses |

![Illustrative loan showing how principal repayment and recoveries affect the loss after default](../../docs/images/readme/03-cost-of-default.svg)

> **Why it matters** One default takes about 2.7 fully repaid loans to earn back (\$5,314 ÷ \$1,957). Approving a borrower who defaults costs far more than declining a good one.

**Default definition**

| `loan_status` | Label |
| --- | --- |
| Fully Paid | Good (0) |
| Charged Off, Default | Bad (1) |
| Current, Late, In Grace Period | Excluded because the outcome is not yet known |

**Key decisions**

| Decision | Rule |
| --- | --- |
| D1 | Use 36-month loans issued in 2012–2015 |
| D2 | Bad = Charged Off or Default |
| D3 | Predict default over the full 36-month term, because the data has no exact default date |
| D4 | Keep `grade`, `sub_grade`, and `int_rate` for benchmarking only, never as model inputs |
| D5 | Fit on 2012, tune on 2013, refit on 2012–2013, validate on 2014, test on 2015 |

---

## 02 · Data Acquisition

**What we did**

1. **Acquire and store:** Converted the accepted-loan file (393 MB compressed, 151 columns) to `loans_raw.parquet` (381 MB). From then on, each task loads only the columns it needs.
2. **Schema and profile:** Counted rows, checked `id` for duplicates, and profiled each column's type, range, and missing rate.
3. **Coverage by year:** Counted loans by year and term, then checked what share of each year has a final outcome.
4. **Availability audit:** Sorted fields into those known at application and those known only after the loan, such as `recoveries`.

**Coverage by issue year (36-month loans)**

| Year | Loans | Final outcome |
| --- | ---: | ---: |
| 2012 | 43,470 | 100.0% |
| 2013 | 100,422 | 100.0% |
| 2014 | 162,570 | 100.0% |
| 2015 | 283,173 | 99.9% |
| 2016 | 323,495 | 71.8% |
| 2017 | 320,419 | 40.1% |

![Share of 36-month loans with final outcomes by issue year](../../docs/images/data-engineering/02-outcome-coverage-by-year.png)

> **Reading the chart** Almost every loan issued in 2012–2015 has a final outcome. Loans from 2016 onward had not finished their 36 months when the data ends in March 2019. Using them would capture only the early defaulters and distort the default rate, so the scope stops at 2015.

**Other findings**

- Of 2,260,701 rows, 33 were summary rows without a numeric ID. The remaining 2,260,668 IDs were all unique.
- `tot_cur_bal` was missing for 52% of 2012 loans and complete from 2013 onward. Fields such as `il_util` only appear from 2015, so they cannot be used.
- Charged-off loans recovered \$1,209 on average and paid \$8,291 in total, compared with \$16,453 for fully paid loans. These post-loan fields are kept for loss analysis in Step 10 but are never model inputs.

---

## 03 · Data Cleaning

**What we did**

1. **Scope filter:** Applied one filter at a time and recorded the row count after each.
2. **Target construction:** Mapped `loan_status` to `default_flag`, then dropped loans with unknown outcomes.
3. **Types and dates:** Converted `term` and `emp_length` to numbers, parsed the dates, and grouped rare `home_ownership` values into `OTHER`.
4. **Blanks and impossible values:** Checked what each missing value means and looked for impossible values. Corrected values only when there was clear evidence of an error.
5. **Save:** Wrote application fields to `loans_clean.parquet` and outcome fields to `loans_outcomes.parquet`, joined by `id`.

**Row count after each filter**

| Filter | Remaining | Removed |
| --- | ---: | ---: |
| Raw file | 2,260,701 | |
| Drop summary rows and duplicate `id` | 2,260,668 | 33 |
| Keep 36-month terms | 1,609,754 | 650,914 |
| Keep issue years 2012–2015 | 589,635 | 1,020,119 |
| Keep individual applications | 589,396 | 239 |
| Drop unknown outcomes | **589,249** | 147 |

![Number of loans remaining after each cleaning filter](../../docs/images/data-engineering/03-loan-counts-after-cleaning.png)

**Default rate by issue year**

| 2012 | 2013 | 2014 | 2015 |
| ---: | ---: | ---: | ---: |
| 13.6% | 12.3% | 13.7% | 14.9% |

> **Reading the result** The year filter removed the most rows, because most loans issued after 2015 have no final outcome yet. 2015 had the highest default rate, which is why the model under-predicts PD on 2015 in Step 08.

**Unusual values (kept, not removed)**

| Check | Rows |
| --- | ---: |
| `dti` below 0 or above 100 | 0 |
| Annual income ≤ 0 | 0 |
| Annual income above the 99th percentile (\$250,000) | 5,380 |
| `revol_util` above 100% (over the credit limit) | 2,203 |

> **Which file to use** Use `loans_clean.parquet` to build features and models. Use `loans_outcomes.parquet` for grades and repayment history. Join the two files on `id` when analyzing outcomes.

---

## 04 · Exploratory Data Analysis

**What we did**

1. **Borrower profile:** Reported the median and middle 50% of the main numeric fields for all years.
2. **Drivers of default:** Split each feature into about 5 equal groups in 2012–2013, then ranked features by the gap between their highest and lowest default rates, counting only groups with at least 500 loans.
3. **Combinations:** Built a FICO × DTI heatmap and flagged feature pairs with correlation above 0.7.
4. **Vintages and grades:** Compared default rates by issue quarter and by Lending Club grade.

**Typical borrower (median, with the middle 50% in brackets)**

| Loan amount | Annual income | DTI | FICO (low) | Revolving utilization |
| ---: | ---: | ---: | ---: | ---: |
| \$10,000 (7,000–16,500) | \$60,000 (43,000–87,600) | 17.3% (11.6–23.6) | 685 (670–710) | 54.6% (36.6–72.2) |

**Default-rate gap by feature (2012–2013)**

| Feature | Lowest group | Highest group | Gap (pp) |
| --- | ---: | ---: | ---: |
| `purpose` | 10.00% | 21.98% | 11.98 |
| `fico_range_low` | 7.04% | 17.41% | 10.37 |
| `annual_inc` | 8.18% | 17.68% | 9.50 |
| `dti` | 9.92% | 16.10% | 6.18 |
| `inq_last_6mths` | 11.11% | 16.72% | 5.61 |
| `revol_util` | 10.04% | 15.00% | 4.96 |
| `home_ownership` | 10.61% | 14.88% | 4.27 |
| `loan_amnt` | 11.06% | 13.68% | 2.62 |

![Default rates across six borrower and loan characteristics](../../docs/images/data-engineering/04-default-rates-by-feature.png)

> **Reading the chart** Higher FICO → fewer defaults, higher income → fewer defaults, higher DTI → more defaults. Every feature moved in the expected direction. Loan amount alone separated little (2.62 pp) because it ignores income, which led to `loan_to_income` in Step 05.

![Default rate and loan count by FICO score band and debt-to-income band](../../docs/images/data-engineering/04-default-rates-by-fico-and-dti.png)

> **Reading the heatmap** The riskiest corner is FICO 660–670 with the highest DTI, at 21.9% (6,430 loans). Even in the top FICO band, DTI still matters: 6.0% with low DTI versus 9.3% with high DTI, so the two features carry different information. The only pairs with correlation above 0.7 were FICO low/high (1.00) and `pub_rec` with `pub_rec_bankruptcies` (0.75), passed to Step 06 for review.

**Default rate by Lending Club grade (2012–2013)**

| A | B | C | D | E | F | G |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 5.6% | 10.6% | 15.9% | 20.6% | 23.0% | 25.6% | 20.5% (39 loans) |

![Default rates by issue quarter and grade, including the Grade G spike in 2013Q2](../../docs/images/data-engineering/04-default-rates-by-quarter-and-grade.png)

**Grade G in 2013Q2**  
The 100% default rate came from a single loan that defaulted (1 of 1).

> Read the loan count alongside each percentage. Grade G had no loans in 2013Q1, so the chart leaves that bar empty. Overall, grade ranks risk well, but the portfolio mix shifted: Grade A's share fell from 35.5% in 2012Q1 to 20.6% in 2013Q4.

---

## 05 · Feature Engineering

**What we did**

1. **Affordability:** Built `loan_to_income`, `ref_payment` (the payment at a fixed 12% over 36 months), `payment_to_income`, and `log_income`.
2. **Credit history:** Built `credit_age_months`, `never_delinquent`, `recent_delinquency`, `recent_inquiries` (capped at 4), and `fico_mid`.
3. **Stability:** Built `emp_years` (with `Unknown` kept as its own group), `home_group`, and `purpose_group`. Location was kept out of the model and reserved for fairness checks in Step 16.
4. **Feature register:** Plotted default rates for every feature in 2012–2013, documented each feature, and saved `loans_features.parquet` with all years for Step 06.

**Default rate by loan-to-income group (2012–2013)**

| `loan_to_income` | Loans | Default rate |
| --- | ---: | ---: |
| 0.1%–10.7% | 28,906 | 10.25% |
| 10.7%–16.0% | 29,009 | 10.77% |
| 16.0%–21.6% | 28,430 | 12.18% |
| 21.6%–28.9% | 28,770 | 13.68% |
| 28.9%–71.2% | 28,777 | 16.66% |

![Default rates rise across five loan-to-income groups in the 2012–2013 training cohort](../../docs/images/data-engineering/05-default-rate-by-loan-to-income.png)

> **Reading the ratio** `loan_to_income` is the loan amount divided by annual income. For example, a \$10,000 loan with \$60,000 annual income gives 16.7%. `payment_to_income` divides the monthly payment by monthly income. Loan amount alone separated only 2.62 pp, but dividing by income raised the gap to 6.41 pp.

**Engineered features ranked by default-rate gap (2012–2013)**

| Feature | Gap (pp) | Note |
| --- | ---: | --- |
| `purpose_group` | 11.98 | Rare purposes combined |
| `fico_mid` | 10.37 | Same ranking as `fico_range_low` |
| `log_income` | 9.50 | Same ranking as `annual_inc` |
| `emp_years` | 6.45 | Includes the `Unknown` group |
| `loan_to_income` / `payment_to_income` | 6.41 | Same ranking, because the rate and term are fixed |
| `recent_inquiries` | 5.61 | |
| `home_group` | 4.27 | `MORTGAGE` 10.61% vs `RENT` 14.88% |
| `credit_age_months` | 4.22 | |
| `never_delinquent` | 0.20 | Almost no signal |
| `recent_delinquency` | 0.00 | No signal |

> **Handoff to Step 06** Several features rank borrowers in the same order, such as `annual_inc` and `log_income`, or `loan_to_income` and `payment_to_income`. Step 06 keeps one from each pair. Features with almost no signal, such as `recent_delinquency`, are dropped by the IV threshold.

---

**Next step**  
Export `loans_features.parquet` for 2012–2015 in Step 05. Step 06 reads the file, selects features using the two halves of 2012, and saves separate WoE fits for tuning and refitting the model. [Step 06 · Data Splitting & Feature Selection](../02_credit_risk_modeling/06_feature_selection.ipynb)
