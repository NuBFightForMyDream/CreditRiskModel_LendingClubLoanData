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
| D5 | Time split | Tune on 2013 after fitting on 2012. Refit on 2012–2013, validate on 2014, and test on 2015. | Keeps later issue cohorts separate during model development |
| D6 | Scope | Steps 01 to 13 first | A complete core before extras |

## PD time split

Split loans by `issue_d`. Each fit learns from its own training cohort.

| Step | Fit or select with | Evaluate with |
|---|---|---|
| 06 · Select features | Fit bins and calculate IV and VIF on the first half of 2012 | Check PSI and WoE rank stability on the second half of 2012 |
| 07 · Tune | Fit WoE, tree encoding and imputation, and candidate models on all of 2012 | Use 2013 to choose hyperparameters and the LightGBM tree count |
| 07 · Compare and calibrate | Refit on 2012–2013 with the selected configurations | Compare on 2014. If calibration is needed, fit it on the first half of 2014 and check it on the second half. |
| 08 · Final test | Lock the model and any calibrator at the end of Step 07 | Evaluate on 2015 (`test_oot`) |

Step 06 saves the feature list and both WoE fits to `Models/selected_features.joblib`. The top-level fit uses 2012–2013 and the nested `tuning_spec` uses 2012. Regenerate this file in Step 06 Task 05 before running Step 07 with an older Drive artifact.

These are retrospective issue-year cohorts using final 36-month outcomes. A historical deployment simulation would also need to check which training outcomes were available on each simulated fit date.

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
| Data leakage | Using information from after approval or fitting preprocessing on evaluation rows | Use application-time features and learn each transform from its fit cohort. [Feature availability](feature_availability.md) · [PD time split](#pd-time-split) | 02, 05–07 |
| Selection bias | We see only approved people; PD for rejected types is unknown | State that results apply to approved-type borrowers | 13 |
| Survivorship bias | In recent years, keeping only finished loans keeps early defaults and early payoffs | Use only years where nearly all loans finished | 03 |
| Right censoring | A loan still being paid has no outcome yet | Exclude it; never label it good | 03 |
| Class imbalance | Far fewer bad loans than good | Use PR-AUC, Gini and KS; recalibrate if resampled | 06, 07 |
| Chronological validation | Later loans can influence feature selection or hyperparameters | Split by `issue_d` and keep the 2015 test for the locked model | 06–08 |
| Probability calibration | Ranking can be right while the percentages are wrong | If needed, fit calibration on the first half of 2014 and check it on the second half | 07, 08 |
| Explainability | A rejected person deserves a reason | Keep an interpretable scorecard; add SHAP | 09, 16 |
| Fairness | Location and job can stand in for protected traits | Exclude location; compare outcomes by group | 16 |
| Reproducibility | Colab forgets everything when it closes | Save to Drive; fix seeds; pin versions | All |

## Standing limitations

- Lending Club, the United States and 2007 to 2018 only. Results may not transfer.
- Most loans were issued while the economy was growing, so stress results lean on assumptions.
- Income is often self-reported.
- LGD, EAD and lifetime PD are estimates, not direct observations.
- This is an educational project. It is not IFRS 9 compliant and must not be used for real lending decisions.
