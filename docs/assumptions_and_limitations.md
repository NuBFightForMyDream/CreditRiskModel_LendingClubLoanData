# Assumptions and Limitations

## Open decisions

![6 ข้อที่ตัดสินใจแล้ว](images/explain/doc-decisions.svg)

To be confirmed in Step 01. Nothing is built until they are.

| # | Decision | Proposal | Why |
|---|---|---|---|
| D1 | Which loans? | 36-month loans issued 2012 to 2015 | They had time to finish before the data ends |
| D2 | What counts as default? | Charged Off or Default | Clear final outcomes |
| D3 | How far ahead do we predict? | The full 36-month term | No exact default date for a 12-month target |
| D4 | Use `grade`, `sub_grade`, `int_rate` in PD? | No, benchmark only | They are another model's output |
| D5 | Time split | Train 2012-2013, validate 2014, test 2015 | Imitates predicting the future |
| D6 | Scope | Steps 01 to 13 first | A complete core before extras |

## What the data supports

Based on published descriptions. Every row needs confirming in Step 02.

| Task | Category | Reason |
|---|---|---|
| Full-term PD | Directly supported | Final outcome in `loan_status` |
| EDA and vintage analysis | Directly supported | Issue date and outcome |
| Credit scorecard | Directly supported | Built from PD |
| Affordability ratios | Requires feature engineering | Built from income and loan terms |
| LGD | Requires proxy variables | Recoveries, but no recovery dates |
| EAD | Requires proxy variables | Principal repaid, but no default date |
| 12-month PD | Requires proxy variables | Default date guessed from `last_pymnt_d` |
| ECL | Requires proxy variables | Inherits LGD and EAD proxies |
| Macroeconomic stress test | Requires external data | Unemployment and rates from FRED |
| Approval and pricing | Simulation only | Rejected applicants' outcomes are unknown |
| IFRS 9 staging | Simulation only | No monthly payment history |
| Monitoring | Simulation only | Later years replayed as if new |
| Fairness by age, gender or race | Not feasible | No such columns reported; proxies only |
| Later bureau columns | Pending dataset verification | May be blank in early years |

## Risk register

![ถามทุกคอลัมน์ว่า 'วันที่เขามาขอกู้ รู้ค่านี้หรือยัง?'](images/steps/step-02-idea-leakage.svg)

![เราเห็นข้อมูลแค่บางส่วน (selection bias)](images/explain/13-selection-bias.svg)

| Risk | What it means here | Plan | Step |
|---|---|---|---|
| Data leakage | Using information from after approval | Only columns marked "Yes" in [feature_availability.md](feature_availability.md) | 02, 05, 06 |
| Selection bias | We see only approved people; PD for rejected types is unknown | State that results apply to approved-type borrowers | 13 |
| Survivorship bias | In recent years, keeping only finished loans keeps early defaults and early payoffs | Use only years where nearly all loans finished | 03 |
| Right censoring | A loan still being paid has no outcome yet | Exclude it; never label it good | 03 |
| Class imbalance | Far fewer bad loans than good | Use PR-AUC, Gini and KS; recalibrate if resampled | 06, 07 |
| Chronological validation | A random split lets the model see the future | Split by `issue_d`; touch the test set once | 06, 08 |
| Probability calibration | Ranking can be right while the percentages are wrong | Calibrate on validation data | 07, 08 |
| Explainability | A rejected person deserves a reason | Keep an interpretable scorecard; add SHAP | 09, 16 |
| Fairness | Location and job can stand in for protected traits | Exclude location; compare outcomes by group | 16 |
| Reproducibility | Colab forgets everything when it closes | Save to Drive; fix seeds; pin versions | All |

## Standing limitations

- Lending Club, the United States and 2007 to 2018 only. Results may not transfer.
- Most loans were issued while the economy was growing, so stress results lean on assumptions.
- Income is often self-reported.
- LGD, EAD and lifetime PD are estimates, not direct observations.
- This is an educational project. It is not IFRS 9 compliant and must not be used for real lending decisions.
