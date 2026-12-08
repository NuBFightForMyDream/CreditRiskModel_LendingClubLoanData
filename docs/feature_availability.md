# Feature Availability

**The one question:** on the day the person applied, did the lender already know this?

If not, the column cannot predict PD. Using it is **data leakage**: the model looks brilliant in testing and fails in real life.

> **Example.** `recoveries` is above zero only when a loan has already failed. A model given this column would "predict" default almost perfectly, by reading the answer.

![Columns grouped by when they become known: only application columns may predict PD](images/feature-timing.svg)

## The matrix

![เงินกู้ 1 ราย มีข้อมูล 6 กลุ่ม เรียงตามเวลา](images/data-dictionary/00-map.svg)

Timings were reviewed in Step 02.

| Columns | Known at | PD feature? | Other use |
|---|---|---|---|
| `loan_amnt`, `term`, `purpose`, `application_type` | 1. Application | Yes | |
| `annual_inc`, `dti`, `emp_length`, `home_ownership` | 1. Application | Yes | |
| `fico_range_*`, `earliest_cr_line`, `delinq_2yrs`, `inq_last_6mths`, `mths_since_last_delinq`, `pub_rec*` | 1. Application | Yes | |
| `revol_bal`, `revol_util`, `open_acc`, `total_acc` | 1. Application | Yes | |
| `tot_cur_bal` and other later bureau columns | 1. Application | If present in all training years | |
| `addr_state`, `zip_code` | 1. Application | Not proposed: fairness | Fairness checks, concentration |
| `verification_status` | 2. Pricing | No: reflects Lending Club's own screening | |
| `grade`, `sub_grade`, `int_rate` | 2. Pricing | Not proposed: Lending Club's own answer | Benchmark |
| `installment` | 2. Pricing | Not directly: it contains `int_rate` | Pricing, EAD |
| `funded_amnt` | 2. Pricing | No: use `loan_amnt` | EAD |
| `issue_d` | 2. Pricing | No | Time split, vintages |
| `out_prncp`, `total_pymnt`, `total_rec_*` | 3. Repayment | **Never** | EAD, realized return |
| `last_pymnt_*`, `last_fico_*`, `last_credit_pull_d` | 3. Repayment | **Never** | Timing proxy |
| `hardship_*`, `settlement_*` | 3. Repayment | **Never** | |
| `loan_status` | 4. Outcome | **Never** | PD target |
| `recoveries`, `collection_recovery_fee` | 4. Outcome | **Never** | LGD |

## Three traps

![3 กับดักที่ดูเหมือนไม่มีอะไร](images/explain/doc-traps.svg)

1. **Hidden pricing.** Installment-to-income looks harmless, but the installment is calculated from Lending Club's rate. Use one fixed reference rate for everyone instead.
2. **Missing years.** A column can be legitimate yet blank before a certain year. The model then learns the year, not the risk.
3. **Meaningful blanks.** A missing `mths_since_last_delinq` may mean "never late". Filling it with the average erases good news.
