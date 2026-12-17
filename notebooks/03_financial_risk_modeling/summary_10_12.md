# Financial Risk Modeling Summary

**English** · [ภาษาไทย](summary_10_12_th.md)

Steps 10–12 estimate how much of a defaulted loan is lost, how much is still owed at default, and combine both with PD into the money we expect to lose.

| Step | What we did | Key result |
| --- | --- | --- |
| [10 · Loss Given Default Modeling](10_lgd_modeling.ipynb) | Built an LGD proxy from recoveries on defaulted loans, compared groups, and tested whether models beat a simple average. | LGD is 89.3% (balance-weighted). No group or model beat one number, so every loan gets 89.31%. |
| [11 · Exposure at Default Estimation](11_ead_estimation.ipynb) | Measured the principal still owed at default, checked it against the repayment schedule, and chose a rule for new loans. | Defaulters still owe 58.1% of the loan on average. EAD = loan amount × 57.7% is only 1.2% off on 2014; the full loan amount is 75.2% off. |
| [12 · Expected Credit Loss Calculation](12_ecl_calculation.ipynb) | Computed PD × LGD × EAD for every loan, totalled it by band, backtested 2015, and simulated IFRS 9 staging, discounting and scenarios. | 2015 ECL \$225.7M (6.2% of lending) vs actual loss \$273.8M (1.21×). PD explains 92.5% of the gap. |

> **Data used** LGD and EAD are estimated on defaulted `train` loans (2012–2013, 18,281 defaults) and checked on defaulted `valid` loans (2014, 22,315). ECL is computed for all `valid` (162,570) and `test_oot` (282,787) loans, and 2015 is the backtest.

> **Proxies** The data has neither a default date nor recovery dates. LGD and EAD are therefore proxies built from the final balances, and ECL inherits them.

---

## 10 · Loss Given Default Modeling

**What we did**

1. Kept defaulted loans only and built the proxy below. None had a zero balance.
2. Looked at the distribution, clipped 18 loans that recovered more than they owed to 0%, and compared the simple and balance-weighted averages.
3. Compared balance-weighted LGD by risk band, loan purpose, loan size and issue year.
4. Tested a single average, a per-band average, linear regression and LightGBM on 2014 defaults.
5. Saved the chosen value to `lgd_table.parquet`.

| Column | Formula | Meaning |
| --- | --- | --- |
| `balance` | `funded_amnt` − `total_rec_prncp` | Principal still owed |
| `net_recovery` | `recoveries` − `collection_recovery_fee` | Money recovered after collection fees |
| `lgd_proxy` | 1 − `net_recovery` ÷ `balance`, clipped to 0–100% | Share of the balance lost |

![LGD proxy distribution on train 2012–2013 with the simple and balance-weighted means](../../docs/images/financial-risk-modeling/10-lgd-distribution.png)

> **Reading the chart** Almost every defaulted loan loses more than 80% of its balance, with one peak around 85% and another near 100%. 5.8% recovered nothing. The simple mean (89.1%) and the balance-weighted mean (89.3%) are almost the same.

**Groups**

| Split | Lowest | Highest | Largest gap vs 89.3% |
| --- | ---: | ---: | ---: |
| Risk band A–F | 88.7% (C) | 89.9% (E) | 0.6 points |
| Loan purpose | 87.7% (vacation, n=132) | 90.7% (car, n=163) | 1.6 points |
| Loan size | 88.1% (> 20k) | 89.9% (≤ 10k) | 1.2 points |

![Balance-weighted LGD proxy by risk band, loan purpose and loan size](../../docs/images/financial-risk-modeling/10-lgd-by-segment.png)

> **Reading the chart** Every bar sits close to the dotted overall line, and the biggest gaps are in the smallest groups. 2013 loans were 1–4 points lower than 2012 in every band. Unfinished collection would make later years *higher*, so data age does not explain this gap.

**Models (valid 2014, actual mean LGD 88.8%)**

| Method | MAE (points) | RMSE (points) |
| --- | ---: | ---: |
| **Single average** | **7.61** | **12.21** |
| Average per band | 7.63 | 12.21 |
| Linear regression | 7.66 | 12.22 |
| LightGBM | 7.70 | 12.21 |

> **Decision** Application-day features cannot predict how much will be recovered, so the simplest method wins: **LGD = 89.31% for every loan**. Recoveries are not discounted, so the proxy slightly understates the true loss. Cutting LGD by 5 points would save about \$34,500 per 100 defaults (average balance at default \$6,902).

---

## 11 · Exposure at Default Estimation

**What we did**

1. Checked what the data shows: there is no default date and no balance on that date, so EAD must be estimated.
2. Built `ead_proxy` = `funded_amnt` − `total_rec_prncp` (the same as `balance` in Step 10) and `ead_share` = `ead_proxy` ÷ `funded_amnt`.
3. Counted `months_paid` from the issue date to the last payment and computed the scheduled balance $B_k$ of a 36-month loan.
4. Compared the proxy with the schedule and charted when borrowers stopped paying.
5. Tested three rules for new loans on 2014 defaults and saved `ead_table.parquet`.

| Measure | Result |
| --- | --- |
| Mean `ead_share` | 58.1% (middle half 39.8–78.3%) |
| Owe more than half the loan | 63.5% of defaulted loans |
| Peak month payments stopped | Month 11; 35.4% stop within 12 months |
| Proxy vs schedule | Mean absolute gap 1.9% of the loan (\$246); signed gap +\$180 |

![Share of the loan still owed at default, train 2012–2013](../../docs/images/financial-risk-modeling/11-ead-share.png)

![Number of defaulted loans by the month payments stopped](../../docs/images/financial-risk-modeling/11-default-month.png)

> **Reading the charts** Most defaulters still owe more than half the loan. Defaults rise quickly in the first year, peak around month 11, and stay high until about month 18. Early defaults are the most expensive, because early payments are mostly interest.

![EAD proxy against the repayment-schedule balance for 2,000 sampled loans](../../docs/images/financial-risk-modeling/11-proxy-vs-schedule.png)

> **Reading the chart** Most points sit on the diagonal, so the proxy matches what the schedule says should be owed. Points far from the line may be overpayments, skipped payments or restructured loans.

**Rules for new loans (valid 2014 defaults, actual total \$154.6M)**

| Method | Predicted total | vs actual | Error per loan |
| --- | ---: | ---: | ---: |
| Full loan amount | \$270.9M | +75.2% | \$5,210 |
| **One share for all (57.7%)** | **\$156.4M** | **+1.2%** | **\$2,451** |
| Share per band (A 53.2% to F 61.6%) | \$156.3M | +1.1% | \$2,440 |

![Predicted total EAD by method against the actual total on 2014 defaults](../../docs/images/financial-risk-modeling/11-ead-methods.png)

> **Decision** **EAD = `loan_amnt` × 57.7%**. Splitting by band saves only \$11 per loan. Using the full loan amount would overstate EAD by \$116.3M and the loss by about \$103.8M (with LGD 89.3%).

---

## 12 · Expected Credit Loss Calculation

**What we did**

1. **Loan-level ECL:** scored PD with the Step 07 model and calibrator, then `ecl` = PD × 89.31% × (57.7% × `loan_amnt`). One loan by hand: 0.1170 × 0.8931 × \$2,078.55 = \$217.24.
2. **Portfolio:** totalled ECL by risk band and compared each band's share of lending with its share of ECL.
3. **Backtest:** compared 2015 ECL with the actual loss, then swapped in actual PD, LGD and EAD one at a time to find the cause.
4. **Staging (simulation):** grouped 2016–2018 loans into Stages 1–3 by status and used a rough 12-month PD for Stage 1.
5. **Discounting and scenarios (simulation):** discounted ECL at each loan's `int_rate` over 1.42 years, weighted three PD scenarios, and saved `ecl_loan_level.parquet`.

| | Valid 2014 | Test 2015 |
| --- | ---: | ---: |
| Loans | 162,570 | 282,787 |
| Mean ECL per loan | \$813 | \$798 |
| Total ECL | \$132.2M | \$225.7M |

**Portfolio by band (test 2015)**

| Band | Amount lent | ECL | ECL % | Mean `int_rate` | Loan share → ECL share |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | \$747.4M | \$21.6M | 2.9% | 8.0% | 20.6% → 9.6% |
| B | \$713.9M | \$31.7M | 4.4% | 9.8% | 19.7% → 14.1% |
| C | \$587.5M | \$33.3M | 5.7% | 10.9% | 16.2% → 14.7% |
| D | \$571.1M | \$39.5M | 6.9% | 11.9% | 15.8% → 17.5% |
| E | \$516.6M | \$43.9M | 8.5% | 12.9% | 14.3% → 19.5% |
| F | \$484.2M | \$55.7M | 11.5% | 14.5% | 13.4% → 24.7% |
| **Total** | **\$3,620.6M** | **\$225.7M** | **6.2%** | **11.3%** | |

![Share of money lent against share of ECL by band, test 2015](../../docs/images/financial-risk-modeling/12-loan-vs-ecl-share.png)

> **Reading the chart** Bands D, E and F (orange) take more of the expected loss than of the lending. Band F is 13.4% of the money lent but 24.7% of ECL (1.85×).

**Backtest (test 2015)**

| Band | Expected | Actual | Actual ÷ expected |
| --- | ---: | ---: | ---: |
| A | \$21.6M | \$22.4M | 1.04× |
| B | \$31.7M | \$37.4M | 1.18× |
| C | \$33.3M | \$41.2M | 1.24× |
| D | \$39.5M | \$50.5M | 1.28× |
| E | \$43.9M | \$54.7M | 1.24× |
| F | \$55.7M | \$67.5M | 1.21× |
| **Total** | **\$225.7M** | **\$273.8M** | **1.21×** |

| Swap in the actual value | Expected → actual | Gap left | Gap closed |
| --- | --- | ---: | ---: |
| **PD** | 12.8% → 14.9% | \$3.6M | **92.5%** |
| LGD | 89.3% → 89.3% | \$48.1M | −0.1% |
| EAD | 57.7% → 58.5% | \$44.9M | 6.4% |

> **Verdict** ECL is too optimistic: every band lost more than expected, and almost the whole \$48.0M gap comes from PD running low in 2015. LGD was right, and EAD was only slightly low. Recalibrate PD on newer data before using ECL for new loans.

**Simulation only (not IFRS 9 compliant)**

| Check | Result |
| --- | --- |
| Stage 1 (Current, Grace) | 519,305 loans, \$3,915.1M outstanding, coverage 4.0% |
| Stage 2 (Late 16–120 days) | 13,593 loans, \$108.7M, coverage 11.4%: **2.8×** Stage 1 |
| Stage 3 (Default, Charged Off) | 73,959 loans but only \$0.17M outstanding, because charged-off balances are 0 |
| Discounting (2015) | \$225.7M → \$192.5M today (−14.7%) |
| Scenarios (2015) | Good \$154.0M · Normal \$192.5M · Bad \$288.8M → weighted **\$204.1M (+6.0%)** |
| Sensitivity (2015) | PD or EAD ±20% moves ECL ±20%; LGD +20% only +12% because LGD is capped at 100% |

> **Why +6.0% exactly** The weights give 0.2 × 0.8 + 0.6 × 1.0 + 0.2 × 1.5 = 1.06, and no PD hit the 100% cap. The number comes from our assumptions, not from the data; Step 15 revisits them.

> **Which band does not pay?** Band F has the thinnest gap between rate and loss: `int_rate` 14.5% vs ECL 11.5%, and only about 0.5 points against the actual 2015 loss of 14.0%, before funding and operating costs. This is a rough comparison (annual rate vs lifetime loss); Step 13 works out real profit.

**What real IFRS 9 needs that this data lacks:** monthly payment history, the change in credit risk since origination, a 12-month PD per loan, economic forecasts, and the exposure of charged-off loans on the reporting date.

---

**Next step**  
Steps 10–12 turn PD into dollars. Step 13 pairs ECL with the Step 09 score to decide which applications to approve. [Step 13 · Credit Decision Strategy](../04_business_strategy/13_credit_decision.ipynb)
