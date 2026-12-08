# Data Dictionary

The columns most likely to matter, grouped by type. The remaining columns are added in Step 02.

> **Checked in Step 02:** `recoveries` and `total_rec_prncp`. The other meanings have not been tested against the data. For *when* each column is known, see [feature_availability.md](feature_availability.md).

## Loan

| Column | Plain meaning |
|---|---|
| `id` | Loan identifier |
| `loan_amnt` | Amount the borrower asked for, possibly reduced by the lender |
| `funded_amnt` | Amount actually lent |
| `term` | 36 or 60 months |
| `int_rate` | Yearly interest rate set by Lending Club |
| `installment` | Monthly payment |
| `grade`, `sub_grade` | Lending Club's own risk rating, A to G |
| `purpose`, `title` | Why the borrower wants the money |
| `issue_d` | Month the loan was issued |
| `application_type` | Individual or joint |
| `policy_code` | Product policy code |

## Financial

| Column | Plain meaning |
|---|---|
| `annual_inc` | Stated yearly income |
| `verification_status` | Whether income was verified |
| `dti` | Monthly debt payments ÷ monthly income, in percent |
| `revol_bal` | Balance on credit cards and similar accounts |
| `revol_util` | Share of available revolving credit in use |
| `tot_cur_bal` | Total balance across all accounts |

## Demographic

| Column | Plain meaning |
|---|---|
| `emp_title`, `emp_length` | Job title and years employed |
| `home_ownership` | Rent, own or mortgage |
| `addr_state`, `zip_code` | State and first three ZIP digits. Fairness-sensitive |

Age, gender and race do not appear to be included.

## Credit history

| Column | Plain meaning |
|---|---|
| `fico_range_low`, `fico_range_high` | FICO score range at application |
| `earliest_cr_line` | Month of the first credit account |
| `delinq_2yrs` | Times 30+ days late in the last two years |
| `inq_last_6mths` | Credit inquiries in the last six months |
| `mths_since_last_delinq` | Months since last late payment. Blank may mean "never" |
| `open_acc`, `total_acc` | Open accounts; accounts ever held |
| `pub_rec`, `pub_rec_bankruptcies` | Negative public records; bankruptcies |

## Repayment and outcome

Known only after the loan is issued. **Never PD features.**

| Column | Plain meaning |
|---|---|
| `loan_status` | Where the loan stood at the snapshot |
| `out_prncp` | Principal still owed |
| `total_pymnt` | All money received |
| `total_rec_prncp`, `total_rec_int` | Principal and interest received. Principal excludes recoveries |
| `recoveries` | Money collected after charge-off, before collection fees |
| `collection_recovery_fee` | Cost of collecting it |
| `last_pymnt_d`, `last_pymnt_amnt` | Last payment date and amount |
| `last_fico_range_low`, `last_fico_range_high` | Most recent FICO, pulled after issue |
| `hardship_*`, `settlement_*` | Hardship plans and settlements |
