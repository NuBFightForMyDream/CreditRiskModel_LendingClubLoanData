# Financial Concepts

No banking background needed. One loan is used throughout; all numbers are illustrative.

> **Our loan:** $10,000, 12% a year, 36 months, $332.14 a month. The borrower stops paying after payment 12.

## Contents

1. [Basic loan terms](#1-basic-loan-terms)
2. [PD: will they stop paying?](#2-pd-will-they-stop-paying)
3. [EAD: how much is still owed?](#3-ead-how-much-is-still-owed)
4. [LGD: how much of that is lost?](#4-lgd-how-much-of-that-is-lost)
5. [ECL: the expected loss in dollars](#5-ecl-the-expected-loss-in-dollars)
6. [WoE and IV: how useful is a feature?](#6-woe-and-iv-how-useful-is-a-feature)
7. [Credit score](#7-credit-score)
8. [Is the model good? AUC, Gini, KS, calibration, PSI](#8-is-the-model-good)
9. [Portfolio terms](#9-portfolio-terms)
10. [IFRS 9 in one minute](#10-ifrs-9-in-one-minute)

## 1. Basic loan terms

| Term | Meaning | Our loan |
|---|---|---|
| Principal | The amount borrowed | $10,000 |
| Interest | The price of borrowing | 12% a year |
| Installment | The fixed monthly payment | $332.14 |
| Default | Seriously failing to pay | After payment 12 |
| Charge-off | The lender records the loan as a loss | Some months later |
| Recovery | Money collected after charge-off | $800, less $100 in collection fees |
| DTI | Monthly debt payments ÷ monthly income | $900 ÷ $5,000 = 18% |

![DTI, credit utilization and FICO score of an invented borrower](images/borrower-measures.svg)

Dataset columns: `loan_amnt`, `int_rate`, `installment`, `loan_status`, `recoveries`, `dti`.

## 2. PD: will they stop paying?

**Probability of Default** is the chance that a borrower defaults within a set period.

If 15 of 100 similar borrowers defaulted, PD is about 15%.

- **12-month PD** looks one year ahead. **Lifetime PD** looks to the end of the loan.
- We start with "did the loan ever default over its full term?", since the dataset has no exact default dates.

In the dataset: estimated from `loan_status` and application-time columns.

## 3. EAD: how much is still owed?

![ยิ่งเบี้ยวเร็ว ยิ่งค้างเยอะ](images/steps/step-11-idea.svg)

**Exposure at Default** is the balance when the borrower stops paying.

$$EAD = \text{funded amount} - \text{principal repaid}$$

After 12 payments, our borrower has repaid $2,944.16 of principal:

$$EAD = 10{,}000 - 2{,}944.16 = \$7{,}055.84$$

In the dataset: `funded_amnt` and `total_rec_prncp` give a **proxy** for loans that have already failed.

## 4. LGD: how much of that is lost?

![LGD = เมื่อเบี้ยวแล้ว เสียกี่ % ของหนี้ที่ค้าง](images/steps/step-10-idea.svg)

**Loss Given Default** is the share of EAD that never comes back.

$$LGD = 1 - \frac{\text{recoveries} - \text{collection fees}}{EAD} = 1 - \frac{800 - 100}{7{,}055.84} = 90.1\%$$

In the dataset: `recoveries` and `collection_recovery_fee` give a **proxy**. Recovery dates are missing, so we cannot adjust for the time spent waiting.

## 5. ECL: the expected loss in dollars

$$ECL = PD \times LGD \times EAD = 15\% \times 90.1\% \times \$7{,}055.84 \approx \$953$$

| | Plain question | Value |
|---|---|---:|
| PD | How likely is default? | 15% |
| LGD | What share is lost? | 90.1% |
| EAD | What is owed? | $7,055.84 |
| **ECL** | **What should we expect to lose?** | **$953** |

No single loan loses $953. Most lose nothing and a few lose thousands; $953 is the average. A lender covers it with interest.

![A $10,000 loan: $7,056 still owed when payments stop, $6,356 lost, and $953 expected loss when 15 of 100 similar loans fail](images/follow-the-money.svg)

## 6. WoE and IV: how useful is a feature?

![WoE บอกว่าคนกลุ่มนี้ปลอดภัยแค่ไหน](images/explain/06-woe.svg)

**Weight of Evidence** replaces a group with one number: is this group safer or riskier than average?

$$WoE = \ln\left(\frac{\text{share of all goods}}{\text{share of all bads}}\right)$$

**Information Value** adds up the evidence across groups: $IV = \sum (\text{share of goods} - \text{share of bads}) \times WoE$

| DTI group | Good | Bad | Share of goods | Share of bads | WoE | IV part |
|---|---:|---:|---:|---:|---:|---:|
| Below 15 | 450 | 30 | 45% | 30% | +0.405 | 0.0608 |
| 15 to 25 | 350 | 40 | 35% | 40% | -0.134 | 0.0067 |
| Above 25 | 200 | 30 | 20% | 30% | -0.405 | 0.0405 |
| **Total** | **1,000** | **100** | | | | **0.1080** |

Positive WoE means safer. A common rule of thumb: IV under 0.02 is useless, 0.1 to 0.3 is medium, and above 0.5 is suspicious and often means leakage.

## 7. Credit score

![คะแนนคือ PD ที่อ่านง่ายขึ้น](images/explain/doc-score.svg)

A score is PD on a friendlier scale, where higher is safer.

$$\text{Score} = \text{Offset} + \text{Factor} \times \ln(\text{odds}), \qquad \text{odds} = \frac{1-PD}{PD}$$

Pick three settings: 600 points at odds of 30 to 1, and 20 points to double the odds (PDO).

- Factor = 20 ÷ ln 2 = 28.85
- Offset = 600 - 28.85 × ln 30 = 501.86

| PD | Odds (good to bad) | Score |
|---:|---:|---:|
| 15.0% | 5.7 | 552 |
| 5.0% | 19.0 | 587 |
| 3.2% | 30.0 | 600 |
| 1.6% | 60.0 | 620 |

## 8. Is the model good?

![AUC วัดอะไร?](images/explain/07-auc.svg)

![ทำไม accuracy หลอกเรา?](images/explain/06-accuracy.svg)

| Measure | Plain question | Reading it |
|---|---|---|
| AUC | Given one good and one bad borrower, how often is the bad one ranked riskier? | 0.5 is a coin flip, 1.0 is perfect |
| Gini | The same thing, rescaled | 2 × AUC - 1 |
| KS | What is the widest gap between the two groups? | Higher is better |
| Calibration | When we say 15%, do 15% default? | Predicted and actual should match |
| Brier score | How far are predictions from outcomes? | Lower is better |
| PSI | Do new applicants look like the old ones? | Under 0.1 stable, over 0.25 large shift |

**Ranking and calibration are different.** A model can rank perfectly yet say 5% where the truth is 15%. Approval mainly needs ranking; ECL needs calibration.

Accuracy misleads here. If 15% default, predicting "nobody defaults" is 85% accurate and useless.

## 9. Portfolio terms

![อย่าใส่ไข่ไว้ในตะกร้าใบเดียว](images/explain/14-concentration.svg)

| Term | Meaning |
|---|---|
| Vintage | All loans issued in the same period, followed as a group |
| Concentration | Too much money in one type of loan |
| Cut-off | The score or PD where approval stops |
| Risk appetite | How much loss the lender will accept |
| Stress test | "What if the economy gets worse?" |

## 10. IFRS 9 in one minute

![IFRS 9 แบ่งหนี้เป็น 3 ขั้น](images/explain/12-stages.svg)

An accounting standard for setting aside money for future credit losses.

| Stage | Loan condition | Loss set aside |
|---|---|---|
| 1 | Normal | Next 12 months |
| 2 | Risk has risen significantly | Whole life |
| 3 | In default | Whole life |

Staging needs monthly payment history, which we do not have. This project **simulates** the idea and does not claim compliance.
